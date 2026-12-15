# Customer Care Assistant (Customer Conversation Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Le richieste dei clienti sono spesso ripetitive (spedizioni, resi, stato degli ordini, appuntamenti) e arrivano anche fuori orario. Con un team piccolo, le risposte rallentano e i casi complessi si confondono con quelli semplici.

**Customer Care Assistant** è un assistente clienti per il sito web, costruito con l'harness **Customer Conversation** di Copilot Studio. Gestisce in autonomia FAQ, stato ordini, prenotazione appuntamenti e troubleshooting di base, e passa i casi complessi a un operatore con il contesto.

L'agente è composto da:

- **Istruzioni** in Markdown a sezioni (ruolo, obiettivo, fonti e strumenti, procedure, escalation, stile, limiti);
- due **Skill** generative: *zava-stato-ordine* e *zava-passaggio-operatore*;
- una knowledge base **Foundry IQ** (`kb-zava-supporto`) con FAQ e politiche;
- il **Workflow** *StatoOrdine*, che legge gli ordini da Dataverse;
- il **Human handoff** *Handoff by email*, che passa la conversazione a un operatore.

Obiettivo indicato dal catalogo: automatizzare il 50-80% delle richieste di primo livello. KPI: first call resolution, ticket deflection rate, tempo di risposta.

!!! warning "Preview"
	L'harness Customer Conversation è in preview. La guida non è ancora stata eseguita in un tenant: validarla in un ambiente di sviluppo.

## Soluzione

1. Per FAQ, policy e troubleshooting l'agente risponde solo dalla knowledge base e cita la fonte; se non trova la risposta lo dice e propone l'operatore
2. Per gli ordini chiede numero ordine ed email e chiama *StatoOrdine*: se i due valori non corrispondono non mostra dati
3. Per gli appuntamenti spiega tempi e condizioni dalla knowledge base, raccoglie servizio, disponibilità, nome ed email e passa la richiesta all'operatore
4. Escala quando il cliente lo chiede, per reclami, rimborsi, problemi di sicurezza o dopo 2 tentativi falliti, con un riepilogo che evita al cliente di ripetere le informazioni

## Esempio di utilizzo

Scenario demo con dati inventati: sono le 21, Giulia Ferri vuole sapere dov'è il suo ordine e prenotare l'installazione del termostato.

1. `Quanto costa la spedizione?` → risposta con citazione della policy
2. `Dov'è il mio ordine ZV-1001?`, poi `giulia.ferri@example.com` → stato *Spedito*, consegna 15/12/2026, tracking TRK0088101
3. `Il termostato fa odore di bruciato.` → domande di sicurezza e passaggio all'operatore
4. `Voglio subito un rimborso.` → passaggio a un operatore (casella di test)

![Skill e tool dell'agente](assets/CustomerCare-Card.png)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
