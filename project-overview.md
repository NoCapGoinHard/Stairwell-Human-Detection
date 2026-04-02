# Progetto: Edge CV Surveillance System - Condominio
**Data di inizio progettazione:** Aprile 2026
**Dominio:** Computer Vision, Edge AI, IoT Security
**Autori:** AI/ML Engineer & Gemini

## 1. Obiettivo del Progetto
Sviluppare un sistema di sorveglianza basato su Computer Vision custom (edge computing) per monitorare le rampe di scale di un condominio. L'obiettivo principale è la rilevazione tempestiva (Early Warning) di comportamenti sospetti (es. ladri che armeggiano con serrature, fanno segni sulle porte o controllano spioncini).

**Pivot Strategico:** Abbandonato l'approccio *Facial Recognition* (pericoloso lato GDPR e inefficace contro ladri mascherati) in favore della *Behavior/Anomaly Detection* (Tracking spaziale e temporale + Pose Estimation).

---

## 2. Architettura Hardware & Network

### 2.1 Sensori (Telecamere)
* **Tipologia:** IP Cameras PoE (Power over Ethernet) con protocollo RTSP/ONVIF.
* **Specifiche:** Illuminatori IR potenti o sensori Starlight/ColorVu per visione notturna ottimale. Ottiche ultragrandangolari (2.0mm - 2.8mm) per i pianerottoli stretti.
* **Topologia (6 Flussi totali):**
    * Ogni installazione è a discrezione dei condomini sulla relativa rampa di scale (decidono loro se averla o no).
    * Cam 1: Piano Terra (Choke Point portone).
    * Cam 2: Porta sul retro (Choke Point secondario).
    * I precedenti punti si possono escludere se Mirko installa la sua telecamera sul Choke Point secondario. Il problema è unificare la ricezione delle notifiche.
    * Cam 3, 4, 5: Pianerottoli P1, P2, P3 (Target Zones).
    * Cam 6: Rampa Attico (Target Zone).

### 2.2 Rete e Failsafe
* **Dorsale:** Switch PoE a cascata nei corrugati, uniti da un cavo Gigabit Ethernet di dorsale.
* **Isolamento:** VLAN dedicata per le telecamere, senza accesso diretto a Internet.
* **Resilienza:** Gruppo di Continuità (UPS) collegato al Compute Node e allo switch principale per garantire il funzionamento (e le notifiche) anche in caso di distacco doloso della rete elettrica.

### 2.3 Compute Node & Storage
* **Edge AI:** NVIDIA Jetson Orin Nano (o simile) per inferenza locale ad alta efficienza energetica tramite TensorRT.
* **Storage:** Server NAS centralizzato per immagazzinare i frame raw ad alta risoluzione preservando le memorie flash del Jetson.

---

## 3. Pipeline di Computer Vision (Rollout in due Fasi)

Per garantire sicurezza dal Day-1 senza attendere i lunghi tempi di raccolta dati, il deploy è diviso in una soluzione immediata e in una successiva evoluzione custom.

### 3.1 Fase 1 (MVP): Deploy Immediato (Human Detection)
Questa fase viene attivata il giorno stesso dell'installazione hardware. Usa modelli pre-addestrati e non richiede fine-tuning preventivo.
* **PREMESSA:** La fase 1 è pensata per essere già sufficiente così, rendendo non indispensabile la fase 2, più avanzata
* **Modello Base:** `YOLOv8 Nano` (o YOLOv10n) pre-addestrato sul dataset standard COCO. Ottimo per la classe `person` generalista.
* **Logica Semplificata:** Niente ROI poligonali complesse. Il sistema analizza l'intero frame (o esclude solo i muri grezzi) alla ricerca di figure umane.
* **Tracking Base:** Viene integrato un tracker leggero (es. `ByteTrack` pre-configurato) unicamente per applicare un *throttle* agli allarmi (es. mandare una sola notifica per persona che sale le scale, anziché una notifica a ogni frame).
* **Output Operativo:** Alert Telegram immediato ("Persona rilevata al piano X") per fornire il primo layer di Early Warning.
* **Funzione Nascosta (Shadow Mode):** Mentre opera come semplice "rilevatore di umani", questo script agisce da data harvester per la Fase 2 (vedi Sezione 4).

### 3.2 Fase 2 (Target Pipeline): Custom Behavior Detection
Una volta raccolti sufficienti dati reali dalla Fase 1, la pipeline viene aggiornata con modelli specializzati per abbattere i falsi positivi e rilevare intenzioni malevole:
* **PREMESSA:** Il sistema della fase 1 è già sufficiente per monitorare e avvertire in tempo reale i condomini, la fase 2 non è indispensabile.
1.  **Motion Detection Leggero:** `Background Subtraction` per skippare i frame statici e risparmiare compute.
2.  **Object Detection Fine-Tuned:** YOLO customizzato sul dataset del condominio per riconoscere `person` sotto luce IR e oggetti specifici (`backpack`, `crowbar`).
3.  **Spatial-Temporal Logic (Loitering):** Definizione di *Polygon ROI* attorno alle porte (con 20-30 cm di buffer). Calcolo dell'intersezione tra la bounding box e la ROI. Se il tempo di permanenza supera una soglia (es. > 15s) -> Alert Stazionamento.
4.  **Pose Estimation (Azione):** `YOLOv8-Pose` (attivato solo nella ROI della porta) per tracciare i keypoint dei polsi e dedurre armeggiamenti.

---

## 4. Strategia di Deploy: "Shadow Mode" & Active Learning

Invece di raccogliere dati artificiali, il sistema usa la **Fase 1 (MVP)** per raccogliere la *Ground Truth* direttamente nell'ambiente finale, evitando il *Domain Shift* (prospettive errate, transiti IR/RGB reali).

### 4.1 Data Harvesting & RLHF via Telegram (Durante la Fase 1)
* **Obiettivo:** Creare il dataset reale del condominio con approccio Human-In-The-Loop (HITL) mentre il sistema fornisce già utilità di base.
* **Funzionamento Edge:** Quando il YOLO pre-addestrato della Fase 1 rileva un evento (`person`), attiva la notifica e salva i frame originali (RAW, senza bbox disegnate) sul NAS.
* **Interfaccia Telegram (Il Bot):** * Il sistema invia al bot Telegram dell'admin un `MediaGroup` (carosello) dei frame compressi dell'evento.
    * Sotto il carosello, compare una `InlineKeyboardMarkup` con i pulsanti per l'annotazione rapida:
        * 🟢 `TP (True Positive - Persona)`
        * 🔴 `FP (False Positive - Ombra/Luce)`
        * 🟡 `FP (Animale)`
        * 🔵 `Anomalia (Da indagare)`
* **Routing automatico:** Al click del pulsante su Telegram, uno script smista le cartelle corrispondenti sul NAS direttamente nelle directory `True_Positives/` o `Hard_Negatives/`, automatizzando la pulizia del dataset per addestrare i modelli della Fase 2.

---

## 5. Constraint e Assunzioni da monitorare
* **Illuminazione:** Gestire il "washout" del frame causato dall'accensione improvvisa delle luci a tempo delle scale.
* **Occlusioni:** Gestire corrieri con pacchi voluminosi o condomini di schiena.
* **Privacy:** Nessun salvataggio permanente di volti, i dati video raccolti servono unicamente per il training temporaneo dei modelli di detection e posa.