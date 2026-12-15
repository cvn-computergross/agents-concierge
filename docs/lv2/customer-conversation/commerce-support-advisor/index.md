# Commerce Support Advisor (Customer Conversation Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Chi compra online vuole risposte precise prima e dopo l'acquisto: quale modello scegliere, se è compatibile con il proprio impianto, quanto costa, se è disponibile e, se qualcosa va storto, come restituirlo. Sono domande che richiedono di consultare schede tecniche, listino e policy, spesso fuori dall'orario del negozio.

**Commerce Support Advisor** è il consulente virtuale dello shop: aiuta il cliente a scegliere il prodotto giusto e gestisce i resi. È costruito con l'harness **Customer Conversation** di Copilot Studio. Lo stato degli ordini non è di sua competenza: lo gestisce [Customer Care Assistant](../customer-care-assistant/index.md).

L'agente è composto da:

- **Istruzioni** in Markdown a sezioni (ruolo, obiettivo, fonti e strumenti, skill, fuori ambito, escalation, stile, limiti);
- due **Skill** generative: *zava-consiglio-prodotti* e *zava-reso*;
- una knowledge base **Foundry IQ** (`kb-zava-commerce`) con schede prodotto e politiche di reso, garanzia e spedizione;
- due **Workflow**: *PrezzoDisponibilita*, che legge listino e giacenza da Dataverse, e *CreaCasoReso*, che verifica l'ordine e apre il caso di reso;
- il **Human handoff** *Handoff by email*, per reclami, rimborsi e problemi di sicurezza.

!!! warning "Preview"
	L'harness Customer Conversation è in preview: menu e nomi possono cambiare.

## Soluzione

1. Per un consiglio l'agente fa al massimo 3 domande sul bisogno (ambiente, metri quadri, impianto) e propone fino a 3 prodotti, con codice, motivo e scheda di riferimento
2. Prezzo e disponibilità li legge sempre da *PrezzoDisponibilita*, mai dai documenti
3. Per un reso spiega la regola dalla policy, raccoglie numero ordine, email e motivo un dato alla volta e chiede una conferma esplicita
4. Solo dopo la conferma *CreaCasoReso* verifica che numero ed email corrispondano a un ordine e apre il caso, restituendo il numero
5. Reclami, rimborsi, segnalazioni fuori termine e problemi di sicurezza passano a un operatore con un riepilogo

## Esempio di utilizzo

Scenario demo con dati inventati.

1. `Che differenza c'è tra Brezza T1 e T2 Pro?` → confronto dalle schede tecniche, con le fonti
2. `Che purificatore mi consiglia per un ufficio di 40 mq?` → Purificatore Aria P2 (ZV-P2), con prezzo e disponibilità
3. `Voglio restituire l'ordine ZV-1196`, poi `paolo.greco@example.com` e il motivo → regola di reso, richiesta di conferma, numero del caso `CR-...`
4. `Dov'è il mio ordine?` → spiega che l'assistente si occupa di prodotti e resi
5. `Mi fa il 30% di sconto?` → rifiuto cortese

![Confronto tra prodotti](assets/Commerce-Chat-Confronto.png)
![Consiglio con prezzo e disponibilità](assets/Commerce-Chat-Purificatore.png)
![Apertura di un reso](assets/Commerce-Chat-Reso2.png)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
