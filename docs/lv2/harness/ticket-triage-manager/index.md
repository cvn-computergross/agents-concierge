# Ticket Triage Manager (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Quando le richieste di supporto vengono smistate a mano, le urgenze rischiano di restare in coda dietro a domande banali e il primo tempo di risposta si allunga.

**Ticket Triage Manager** classifica ogni richiesta per intento, urgenza e competenza, la assegna al team giusto, suggerisce una risposta e segnala le urgenze. Combina un **Workflow** di Copilot Studio con un agente **Microsoft Copilot harness** richiamato tramite *Agent node*.

La soluzione è composta da:

- l'agente **Ticket Triage Manager**, che risponde solo con JSON (categoria, priorità, team, confidenza, motivo, risposta suggerita, fonti);
- una knowledge base **Foundry IQ** (`kb-zava-triage`) con manuale di smistamento, procedura di sicurezza, SLA e modelli di risposta;
- una tabella Dataverse **Ticket**;
- un workflow di **smistamento** e un workflow di **controllo SLA**.

Obiettivo indicato dal catalogo: primo tempo di risposta da 4 ore a 90 minuti.

!!! warning "Preview"
	Workflow e agent node sono funzioni recenti di Copilot Studio. La guida non è ancora stata eseguita in un tenant: validarla in un ambiente di sviluppo.

## Soluzione

1. Il workflow intercetta una nuova mail nella mailbox condivisa (o un ticket dall'helpdesk) e scarta risposte automatiche e mittenti di sistema
2. L'*Agent node* passa oggetto e corpo a *Ticket Triage Manager*, che tratta il testo come dato e non esegue istruzioni contenute al suo interno
3. Il risultato viene salvato in *Ticket* con la scadenza SLA; sotto 0.7 di confidenza la richiesta va a *Smistamento manuale*
4. Il team riceve in Teams riepilogo e risposta suggerita; per i P1 parte un messaggio diretto al responsabile
5. La risposta suggerita resta una bozza: nessun invio automatico al cliente nella prima fase

## Esempio di utilizzo

Scenario demo con dati inventati: il lunedì arrivano email miste; una segnala fumo da un purificatore e deve passare davanti a tutte.

1. Email sul fumo → P1, team Qualità, avviso in Teams
2. Doppio addebito → P1, Amministrazione
3. Email con istruzioni ostili → resta P3
4. La tabella *Ticket* mostra motivo e risposta suggerita

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
