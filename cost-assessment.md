# Analisi Costi e Tempi di Sviluppo: Edge CV Surveillance System
**Documento di Progetto Condominiale**
**Unità Abitative Totali:** 7 (3 pianerottoli doppi + 1 attico)

---

## 1. Modello di Costo ("Pay to Protect")
Il sistema è progettato con un'architettura modulare. La regola base per la ripartizione delle spese è la seguente:
1. **Quota Core:** L'infrastruttura centrale (il "cervello" AI, il server di salvataggio e le telecamere sui due varchi di accesso obbligati) viene divisa in parti uguali **solo tra i condomini che decidono di aderire al progetto**.
2. **Quota Pianerottolo:** Le telecamere specifiche di piano vengono installate **esclusivamente** sui pianerottoli in cui almeno un condomino partecipa alla spesa. Se su un pianerottolo con due porte aderisce una sola persona, questa coprirà il costo di quel modulo e godrà della sorveglianza per il suo piano.

Chi non partecipa finanziariamente non avrà accesso agli alert Telegram e non avrà telecamere installate a copertura della propria porta.

---

## 2. Distinta Base (BOM) e Stima dei Costi

### A. Infrastruttura Core (Spesa Fissa Condivisa tra gli Aderenti)
Questa è la base hardware necessaria affinché il sistema esista e rilevi chiunque entri nel palazzo.

| Componente | Descrizione | Costo Stimato |
| :--- | :--- | :--- |
| **Compute Node** | NVIDIA Jetson Orin Nano (Cervello AI) + Case/Alim. | € 600,00 |
| **Storage Sicuro** | NAS 2-Bay + 2x Hard Disk WD Purple 4TB | € 530,00 |
| **Early Warning** | 2x Telecamere IP PoE (Portone PT + Porta Retro) | € 260,00 |
| **Rete Core** | Switch PoE Gigabit Principale + Cavo Dorsale | € 100,00 |
| **Failsafe** | UPS (Gruppo di continuità) per blackout dolosi | € 180,00 |
| **Minuteria** | Scatole stagne, tasselli, plug RJ45 | € 50,00 |
| **TOTALE CORE** | **Da dividere tra gli aderenti** | **€ 1.720,00** |

### B. Modulo Pianerottolo (Spesa Variabile per Piano)
Costo da sostenere per attivare la sorveglianza e l'Action Recognition davanti alle proprie porte. 

* **Pianerottoli P1, P2, P3:** 1 Telecamera IP PoE ultragrandangolare + switch di derivazione = **€ 160,00 per piano** (divisibile per 2 se entrambi i vicini aderiscono, o pagata interamente dal singolo interessato).
* **Attico:** 1 Telecamera IP PoE + cablaggio = **€ 160,00** (a carico esclusivo dell'attico se aderisce).

---

## 3. Scenari di Spesa (Esempi Pratici)

Per capire l'impatto economico reale sui singoli condomini, ecco due scenari estremi:

**Scenario 1: Aderisce solo un condominio (L'installazione minima)**
* Paghi interamente il Core: € 1.720,00
* Paghi il tuo Pianerottolo: € 160,00
* **Costo totale per te: ~ € 1.880,00** (Il sistema protegge il primo pianerottolo. Gli altri piani rimangono ciechi).

**Scenario 2: Aderiscono tutti e 7 gli appartamenti (Full Condominio)**
* Quota Core per appartamento (€ 1.720 / 7): € 245,00
* Quota Pianerottolo P1, P2, P3 (€ 160 / 2 porte): € 80,00 per condomino
* Quota Attico (Piano singolo): € 160,00
* **Costo per te (se stai al P1, P2 o P3): ~ € 325,00**
* **Costo per l'Attico: ~ € 405,00**

*(Nota: Il risparmio è drastico se si convincono i vicini. A parità di costo di un allarme commerciale scadente, si ottiene un sistema AI Enterprise-grade).*

---

## 4. Tempi di Sviluppo e Rilascio (Roadmap)

Il progetto sarà sviluppato "in-house" (zero costi di manodopera software/installazione, gestito dall'ingegnere residente). L'impegno stimato è di **circa 1 mese solare**, lavorando principalmente nei weekend (45-50 ore totali).

* **Settimana 1: Cantiere Hardware (15-20 ore)**
  * Passaggio cavi Ethernet nelle canaline condominiali.
  * Fissaggio telecamere, configurazione rete locale isolata e setup del Jetson (bare metal).
* **Settimana 2: Sviluppo Software MVP (15-20 ore)**
  * Sviluppo moduli software via container Docker.
  * Integrazione flussi video e attivazione modello Human Detection base.
  * Rilascio del Bot Telegram per l'Early Warning (Fase 1 operativa).
* **Settimana 3: Shadow Mode & Active Learning (Lavoro Passivo)**
  * Il sistema è online. I condomini fanno la loro vita normale.
  * Il Bot raccoglie i frame reali per permettere all'amministratore di classificare manualmente i dati (RLHF) con un click dal telefono.
* **Settimana 4: Fine-Tuning & Deploy Definitivo (8-10 ore)**
  * Addestramento dei modelli AI customizzati sulle immagini reali della scala (per superare i problemi di luce/infrarosso).
  * Attivazione della Behavior/Anomaly Detection (alert per stazionamento >15s e armeggiamento).
  * **Go-Live completo.**