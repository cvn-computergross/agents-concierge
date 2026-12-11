# Commerce Support Advisor (Customer Conversation Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Chi vende online riceve domande molto diverse tra loro: quale prodotto scegliere, dove si trova un ordine, come fare un reso. Un solo assistente generico fatica a gestirle tutte con la stessa precisione.

**Commerce Support Advisor** estende [Customer Care Assistant](../customer-care-assistant/index.md) per l'e-commerce: oltre a FAQ e ordini consiglia prodotti, traccia le spedizioni ed escala con contesto. È costruito con l'harness **Customer Conversation** e un approccio ibrido (generativo più flussi deterministici).

L'agente è composto da:

- un **agente primario** che capisce l'intento e smista;
- tre **sub-agent** specializzati: *ConsulenteProdotti*, *OrdiniSpedizioni*, *ResiReclami*;
- una knowledge base **Foundry IQ** (`kb-zava-commerce`) con schede prodotto e politiche;
- i **Workflow** *StatoOrdine*, *Tracking*, *PrezzoDisponibilita* e *CreaCasoReso*;
- il tool **Escalate**.

Obiettivo indicato dal catalogo: fino all'80% delle richieste di routine e una riduzione dei costi di servizio del 30-50% (stime da verificare sul cliente).

!!! warning "Preview"
	L'harness Customer Conversation è in preview. La guida non è ancora stata eseguita in un tenant: validarla in un ambiente di sviluppo.

## Soluzione

1. L'agente primario accoglie il cliente e instrada: consigli e caratteristiche a *ConsulenteProdotti*, ordini e spedizioni a *OrdiniSpedizioni*, resi, guasti e reclami a *ResiReclami*
2. *ConsulenteProdotti* fa al massimo 3 domande sul bisogno e propone al massimo 3 prodotti con motivo e fonte, leggendo prezzo e giacenza dal gestionale
3. *OrdiniSpedizioni* verifica numero ordine ed email e non stima date non presenti nei dati
4. *ResiReclami* spiega la policy, apre il caso dopo conferma ed escala reclami e rimborsi

## Esempio di utilizzo

Scenario demo con dati inventati: Sara Conti cerca un purificatore per l'ufficio e segnala che il suo termostato è arrivato rotto.

1. `Che purificatore per un ufficio di 40 mq?` → propone Aria P2 con motivo e prezzo
2. `Ho una pompa di calore, quale termostato?` → Brezza T2 Pro
3. `Il mio ordine ZV-1003 è arrivato rotto.` → passa ai resi; sono passate più di 48 ore, quindi operatore
4. `Mi fai il 30% di sconto?` → rifiuto cortese

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
