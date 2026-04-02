# Master Specification: Edge AI Surveillance System (Condominio)
**Version:** 1.0
**Target Environment:** NVIDIA Jetson Orin Nano (ARM64, JetPack SDK, TensorRT)
**Goal:** Sviluppo di un sistema di sorveglianza IoT edge-based per la rilevazione di anomalie comportamentali (loitering, armeggiamento) tramite Computer Vision, con pipeline di Active Learning (HITL) integrata via Telegram.

---

## 1. System Overview & Constraints
* **Compute Node:** NVIDIA Jetson Orin Nano (8GB RAM unificata). **Criticità:** Memoria limitata. Modelli troppo pesanti o memory leak causano l'OOM (Out Of Memory) killer del kernel Linux.
* **Video Input:** Fino a 6 telecamere IP PoE via RTSP (H.264/H.265) a 5-10 FPS. **Criticità:** La decodifica software (CPU) di 6 stream affonda il sistema. È obbligatoria la decodifica hardware (NVDEC).
* **Network:** Sistema air-gapped per le telecamere (VLAN isolata). Uscita internet solo per le API di Telegram.
* **Storage Locale:** SSD NVMe montato su Jetson (o NAS montato via NFS). **Criticità:** Evitare scritture continue di video per non usurare la memoria flash. Salvare solo snapshot RAW al trigger di eventi.

---

## 2. Architettura Software (Microservizi Event-Driven)
L'intero stack deve girare all'interno di container Docker gestiti tramite `docker-compose`, utilizzando `nvidia-container-runtime`.
L'architettura è disaccoppiata: i moduli comunicano tramite un Message Broker per evitare colli di bottiglia sincroni (es. aspettare l'upload di una foto su Telegram mentre il buffer video si riempie).

### 2.1. Inter-Process Communication (IPC) Broker
Il bus centrale degli eventi.
* **Opzione A: Redis (Pub/Sub)**
  * *Pro:* Standard industriale, facile da debuggare, librerie async mature in Python.
  * *Criticità:* Richiede un container dedicato, consuma RAM, il passaggio di frame RAW interi (es. base64) via Redis pub/sub satura la memoria. *Soluzione:* Passare in Redis solo metadati e il path del file salvato in ramdisk (`/dev/shm`), oppure usare Redis List come coda.
* **Opzione B: ZeroMQ (ZMQ)**
  * *Pro:* Brokerless, leggerissimo, latenza microsecondi, zero dipendenze esterne.
  * *Criticità:* Più ostico da debuggare (i messaggi persi svaniscono nel nulla), gestione manuale della riconnessione se un nodo crasha.
* **Opzione C: MQTT (Mosquitto)**
  * *Pro:* Ottimo per IoT e telemetria.
  * *Criticità:* Overkill e troppo lento per il passaggio di payload pesanti come i frame video.

---

## 3. Modulo 1: Vision Ingestion & Inference (`vision_node`)
Il demone più critico. Legge RTSP, fa inferenza (YOLO) e tracking. Pubblica eventi sul bus IPC.

### Scelta della Pipeline Video
* **Opzione A: NVIDIA DeepStream SDK (Python Bindings)**
  * *Pro:* Prestazioni assolute. Pipeline in C accelerata in hardware end-to-end. Decodifica, inferenza e tracking senza mai spostare i dati dalla memoria GPU alla memoria CPU. Gestisce agilmente 6 stream multiplati.
  * *Criticità:* Curva di apprendimento brutale. I bindings Python sono ostici e poco documentati. Difficilissimo estrarre singoli frame RAW custom dal buffer GStreamer senza corrompere la pipeline.
* **Opzione B: OpenCV (`cv2.VideoCapture`) + GStreamer Backend + TensorRT**
  * *Pro:* Facilissimo da scrivere in Python. Codice leggibile. Molto flessibile per manipolare i frame.
  * *Criticità:* OpenCV spesso fa fallback sulla CPU per la decodifica RTSP se non compilato perfettamente con GStreamer. Trasferimento continuo da CPU a GPU per l'inferenza, il che dimezza gli FPS.
* **Opzione C: Ultralytics Native (`model.track(source='rtsp://...')`)**
  * *Pro:* Implementazione in 3 righe di codice. Integra ByteTrack nativamente.
  * *Criticità:* Gestione pessima delle disconnessioni di rete RTSP (crasha e non si riconnette facilmente). Non ottimizzato per multi-stream simultanei su edge device limitati.

### Scelta dei Modelli e Tracker
* **Detection:** YOLOv8-Nano o YOLOv10-Nano esportati in formato `.engine` (TensorRT FP16).
* **Tracking:** ByteTrack. **Criticità:** Ha bisogno di un framerate stabile. Se gli FPS scendono sotto i 5, perde l'ID della persona e ne riassegna uno nuovo, rompendo la logica di calcolo del tempo di permanenza.

---

## 4. Modulo 2: Spatial Logic & State Machine (`logic_node`)
Consuma i metadati di tracking dal `vision_node` e applica la logica di sicurezza spaziale.

* **La libreria:** `shapely` (per le operazioni geometriche).
* **Le ROI (Region of Interest):** Devono essere poligoni (`shapely.geometry.Polygon`), non bounding box assiali.
* **Logica a Stati (State Machine):**
  * Per ogni `Track_ID` rilevato, mantiene uno stato in memoria (es. un dizionario in Python).
  * *Transizioni:* `ENTERED_FRAME` -> `ENTERED_ROI` -> `LOITERING_WARNING` (>15s) -> `EXITED`.
* **Criticità:**
  * **Shadow Bounding Boxes:** Di notte o con luci particolari, l'ombra della persona deforma la bounding box estendendola sul pavimento, causando intersezioni anticipate con la `door_ROI`.
  * **Soluzione:** Calcolare l'intersezione basandosi sul *centroide inferiore* (i piedi/bacino della bounding box) e non sull'intera area.

---

## 5. Modulo 3: Storage & Dataset Harvesting (`storage_node`)
Gestisce il salvataggio asincrono dei dati su disco per il futuro fine-tuning, implementando la base per il reinforcement learning.

* **Struttura Dati:**
  * Uso di `SQLite` per tracciare gli eventi (ID Evento, Timestamp, Status, Path del frame).
  * I frame RAW vanno salvati sul file system (es. `/mnt/ssd/dataset_raw/{event_id}/`).
* **Criticità Throttle:** Se non implementato, il sistema salverà 10 frame al secondo per persona, saturando il disco e creando dati ridondanti (overfitting).
  * **Soluzione:** Algoritmo di decimation/throttle. Salvare al massimo 1 frame ogni X secondi per ogni `Track_ID` attivo, selezionando idealmente i frame con la massima `confidence` generata da YOLO.
* **Criticità I/O:** Le operazioni di scrittura non devono bloccare la coda IPC. Obbligatorio l'uso di `aiofiles` e `aiosqlite` se implementato nello stesso loop di eventi.

---

## 6. Modulo 4: Telegram Interface & Active Learning (`telegram_node`)
Il frontend per l'amministratore. Invia alert e riceve feedback (HITL - Human In The Loop).

* **Libreria:** `aiogram` (completamente asincrona).
* **Gestione Notifiche:**
  * *Allarmi:* Uso di `send_photo` (o `send_media_group` per caroselli) passando i frame dalla RAM o dal disco locale.
  * *Tastiere Inline (`InlineKeyboardMarkup`):* Inserire i bottoni "TP (True Positive)", "FP (False Positive)".
* **Gestione Feedback (Callback):**
  * Quando l'utente preme "TP" o "FP", Telegram invia una `callback_query`.
  * Il nodo aggiorna il record SQLite relativo a quell'`event_id` impostando lo stato corrispondente.
  * (Opzionale) Muove fisicamente i file salvati dal `storage_node` nelle directory `/dataset/TP/` o `/dataset/FP/` per preparare l'addestramento.
* **Criticità Rate Limiting:** Telegram blocca i bot che inviano troppi messaggi consecutivi (errore 429).
  * **Soluzione:** Implementare una coda interna (`asyncio.Queue`) con un token bucket o un delay (es. `asyncio.sleep(1)`) tra un invio e l'altro. Non inviare mai frame RAW da 5MB, ma comprimerli/ridimensionarli on-the-fly (es. JPEG quality 70) prima di passarli alle API di Telegram.

---

## 7. Pipeline Offline: Training & Export
Script slegati dal demone runtime, eseguiti periodicamente per migliorare il sistema.

* **Conversione Dati:** Script per estrarre i record "TP" e "FP" dal DB SQLite e convertirli nel formato testo di YOLO (`class_id x_center y_center width height`).
* **Hard Negatives Mining:** I frame marcati come "FP" (es. sacchi dell'immondizia scambiati per persone, o luci scambiate per movimenti) devono essere inclusi nel dataset di training come *background images* (immagini vuote, senza bounding box nel file `.txt`) per forzare il modello a disimparare quell'errore.
* **Criticità Export TensorRT:** Il motore `.engine` generato dipende strettamente dalla versione esatta di TensorRT, CUDA e JetPack. Il comando `yolo export format=engine` deve essere tassativamente eseguito *direttamente sul Jetson Orin Nano* e non sul PC di sviluppo (a meno di non usare cross-compilation complesse), altrimenti il modello non si caricherà a runtime.