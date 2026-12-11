# Lab Guide (Commerce Support Advisor · Microsoft Harness)

??? info "Contattaci"
	Gli agenti proposti sono pensati come **primi use case**, utili a prendere confidenza con gli strumenti **in modo pratico**.  Per avere un confronto approfondito, supporto diretto, o condividere del feedback, **consigliamo il contatto con il team** Computer Gross. Per conttarci fare riferimento alla pagina: [**concierge.computergross.it/contattaci**](https://concierge.computergross.it/contattaci/).

!!! warning "Funzioni in preview"
	Diverse funzioni usate in questa guida sono in preview (harness Customer Conversation, trigger e workflow come tool): menu e nomi possono cambiare. La guida non è ancora stata eseguita in un tenant: validarla in un ambiente di sviluppo prima di proporla a un cliente.

!!! note "Scenario demo Zava"
	L'azienda Zava, le persone, i prodotti, gli ordini e le fatture usati negli esempi sono **inventati** e servono solo per demo. I documenti e i dati di esempio sono nel kit [Kit-demo-Zava.zip](../../../downloads/harness/zava/Kit-demo-Zava.zip): cartelle `kb-*` (da caricare nelle knowledge base Foundry IQ), `dati` (file Excel da importare in Dataverse), `fatture` (PDF fac-simile) e `test` (casi e risultati attesi).

## Prerequisiti

### Setup Copilot Studio

Copilot Studio è contenuto all'interno di Microsoft 365, per cui come prima cosa è necessario essere in possesso di un valido account Microsoft 365.

Se non si è già in possesso di un account valido, è possibile attivare una licenza tramite il marketplace Computer Gross.  Eventualmente, solo per tenant di prova è possibile navigare alla pagina [Piani e prezzi di Microsoft 365 per aziende | Microsoft 365](https://www.microsoft.com/it-it/microsoft-365/business/microsoft-365-plans-and-pricing) ed attivare una licenza gratuita tramite l'opzione `Prova gratuitamente`.

Una volta in possesso di un valido account Microsoft 365, occorre fare accesso a Copilot Studio. E' possibile attivare una trial gratuita seguendo i seguenti passaggi:

1. Navigare su [aka.ms/TryCopilotStudio](https://aka.ms/TryCopilotStudio)
2. Inserire l'indirizzo mail dell'account Microsoft 365.
3. Seguire il wizard fino a raggiungere `Start free trial`.

??? info "Copilot Studio Trail"
	Per maggiori informazioni sulla versione di prova ed ulteriori approfondimenti sull'attivazione di Copilot Studio, consultare la documentazione ufficiale [Get access to Copilot Studio - Microsoft Copilot Studio | Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-licensing-subscriptions)

### Setup nuovo ambiente developer

Usando lo stesso account usato nel punto precedente, è possibile attivare un piano gratuito per sviluppatori in modo da avere un ambiente sicuro e slegato dai dati aziendali, utile a fare i propri test.

1. Fare login all'interno del portale https://aka.ms/PowerAppsDevPlan
2. Inserire l'indirizzo mail utilizzato nei precedenti punti ed attivare la prova
3. Questo genererà un ambiente con il vostro nome, che sarà possibile visualizzare in alto a destra rispetto all'interfaccia di Power Apps o Copilot Studio. Ad esempio `Mario Rossi's environment`

??? note "Power Platform Environments"
	Gli ambienti della Power Platform sono un concetto fondamentale per gestire la segmentazione dei dati ed il rilascio delle nuove applicazioni (come gli *agenti*). Il loro approfondimento è fuori dagli scopi di questa guida ma è consigliabile un approfondimento presso la documentazione ufficiale [Power Platform environments overview - Power Platform | Microsoft Learn](https://learn.microsoft.com/en-us/power-platform/admin/environments-overview).

### Requisiti per harness e Foundry IQ

- Ambiente Power Platform con Dataverse (Dataverse for Teams non supporta il Microsoft Copilot harness).
- Copilot Credits disponibili o pay-as-you-go. Le esecuzioni autonome possono bloccarsi senza crediti.
- Servizio Foundry IQ (Azure AI Search), tier Basic o superiore, in una [regione con agentic retrieval](https://learn.microsoft.com/azure/search/search-region-support).
- Progetto Microsoft Foundry con due modelli distribuiti (*Global Standard*, a consumo): `text-embedding-3-small` per indicizzare i documenti, `gpt-5-nano` per pianificare le query.
- Ruolo Owner o User Access Administrator per assegnare i ruoli.
- Non serve uno Storage Account: i documenti si caricano con **Upload files**.

### Ruoli

| Dove | A chi | Ruolo |
| --- | --- | --- |
| Servizio Search | Il proprio utente | Search Service Contributor, Search Index Data Contributor, Search Index Data Reader |
| Risorsa Foundry | Managed identity del servizio Search | Cognitive Services User, Cognitive Services OpenAI User |

Sul servizio Search abilitare l'accesso basato su ruoli e la system-assigned managed identity.

## Knowledge base Foundry IQ

In Foundry ci sono due livelli, ognuno con i suoi campi:

| Livello | Campi da compilare | A cosa serve |
| --- | --- | --- |
| Knowledge base (`kb-`) | Name, Description, Chat completions model, Retrieval reasoning effort, Retrieval instructions | *Description* dice all'agente quando usarla. *Retrieval instructions* dicono al modello come cercare e in quale knowledge source. |
| Knowledge source (`ks-`) | File, Name, Description, Embedding model | *Description* dice al modello cosa contiene quella fonte, per sceglierla. |

### Procedura nel portale Foundry

1. Aprire il progetto, poi **Build > Knowledge** e collegare il servizio Search.
2. Creare la knowledge base e compilare i campi indicati in [Knowledge base](#knowledge-base).
3. In **Knowledge sources (Foundry IQ)** premere **Upload files**, selezionare i file e compilare i campi indicati in [Knowledge source](#knowledge-source). Premere **Create**.
4. Attendere che la knowledge source mostri il numero di file corretto, poi salvare la knowledge base.
5. Provare 4-5 domande: nel portale Azure, servizio Search, **Agentic retrieval > Knowledge bases**, oppure direttamente dall'agente in Copilot Studio.

### Knowledge base

- **Name**: `kb-zava-commerce`
- **Description** (da usare anche come descrizione del tool Foundry IQ in Copilot Studio):

```
Schede tecniche dei prodotti Zava (termostati, purificatori, sensore, filtro) e politiche di spedizione, resi, garanzia e pagamenti. Usala per consigliare e confrontare prodotti e spiegare acquisto e reso. Prezzi e disponibilità aggiornati non sono qui.
```

- **Chat completions model**: `gpt-5-nano`
- **Retrieval reasoning effort**: `Low`. Con effort *Minimal* le retrieval instructions non vengono usate.
- **Retrieval instructions**:

```
Domande su prodotti, caratteristiche, compatibilità e confronti: usa ks-zava-prodotti. Domande su spedizione, reso, garanzia, pagamento e installazione: usa ks-zava-supporto. Mantieni nella query codici prodotto (ZV-...) e metri quadri.
```

- **Advanced settings**: valori predefiniti.

![Configurazione knowledge base](assets/Commerce-KB-Config.png)

!!! note "Tips"
	Se *Microsoft Retriever 1* dà l'errore `Agentic retrieval is not available in this region`, usare `gpt-5-nano`.

### Knowledge source

La knowledge base raggruppa due knowledge source.

**Knowledge source 1** · **Upload files**, cartella `kb-prodotti` del kit (6 file):

- **Name**: `ks-zava-prodotti`
- **Description**:

```
Schede tecniche dei prodotti Zava: termostati Brezza T1 e T2 Pro, purificatori Aria P1 e P2, sensore Clima S1, filtro ZV-F2.
```

- **Embedding model**: `text-embedding-3-small`

![Creazione knowledge source](assets/Commerce-KS-Create.png)

**Knowledge source 2** · **Add sources > Use existing sources**: selezionare `ks-zava-supporto`, già creata per [Customer Care Assistant](../customer-care-assistant/lab-guide.md#knowledge-source). Non ricaricare i file.

![Knowledge source attiva](assets/Commerce-KS-Active.png)

!!! note "Tips"
	Non caricare Excel, fatture e test: sono dati per Dataverse e per le prove. Ricaricare lo stesso file crea un duplicato. Usare Azure Blob (Indexed) al posto di **Upload files** solo con file già in Blob Storage, più di 200 file, aggiornamento pianificato o permessi per documento.

## Prerequisiti specifici

- [Customer Care Assistant](../customer-care-assistant/lab-guide.md) completato: questo agente ne riusa workflow ed escalation.
- Catalogo prodotti esportabile, API del corriere o campo tracking nell'ERP/CRM. Per la demo usare `dati/prodotti.xlsx` e `dati/ordini.xlsx` del kit; per il tracking usare il campo `Tracking` della tabella ordini (nessun corriere reale).

## Analisi dello storico

Classificare le richieste degli ultimi 3 mesi in: prodotto, ordine/spedizione, reso/reclamo, altro. Definire per ciascuna categoria cosa è risolvibile senza operatore.

!!! note "Contenuti della knowledge base"
	In un progetto reale preparare un documento per prodotto: nome, codice, categoria, per chi è adatto, caratteristiche, compatibilità, link. Evitare prezzi e disponibilità nei documenti: leggerli con un flow dal gestionale. 

## Creazione Agente da Copilot Studio

Navigare all'interno di [Copilot Studio](https://copilotstudio.microsoft.com/) e creare un nuovo agente con harness **Customer Conversation**.

- **Nome**:

```
Assistente Shop
```

## Istruzioni dell'agente primario

```
Accogli il cliente e capisci l'intento. Instrada: consigli e caratteristiche a /ConsulenteProdotti; ordini e spedizioni a /OrdiniSpedizioni; resi, guasti e reclami a /ResiReclami.
Non rispondere tu a domande di competenza di un sub-agent. Se la richiesta e fuori ambito, dillo e proponi l'operatore.
Rispondi nella lingua del cliente.
```

## Collegamento a Foundry IQ

Nella scheda **Build**, card dell'agente, sezione **Microsoft IQ > Foundry IQ**:

- **Endpoint**: URL del servizio Search (pagina *Panoramica* nel portale Azure).
- **Autenticazione**: `Microsoft Entra ID Integrated`.
- Selezionare la knowledge base e, nella descrizione del tool, usare la *Description* della knowledge base.

!!! note "Tips"
	Il proprio account deve avere *Search Index Data Reader* sul servizio Search, altrimenti l'elenco delle knowledge base è vuoto. Ogni agente può avere una sola connessione Foundry IQ: per questo una knowledge base può raggruppare più knowledge source.

Scegliere `kb-zava-commerce`, premere **Add to agent** e poi **Save**.

## Sub-agent

Aggiungere i tre sub-agent dal tab **Build**. Le descrizioni non devono sovrapporsi, perché guidano il routing.

| Nome | Descrizione | Tool | Istruzioni chiave |
| --- | --- | --- | --- |
| `ConsulenteProdotti` | Consiglia e confronta prodotti | Foundry IQ `kb-zava-commerce`, flow `PrezzoDisponibilita` | Fai al massimo 3 domande sul bisogno, proponi massimo 3 prodotti con motivo e fonte |
| `OrdiniSpedizioni` | Stato ordine e tracking | Flow `StatoOrdine`, flow `Tracking` | Verifica numero ordine ed email, non stimare date non presenti nei dati |
| `ResiReclami` | Resi, garanzia, reclami | Foundry IQ, flow `CreaCasoReso`, Escalate | Spiega la policy, apri il caso dopo conferma, escala reclami e rimborsi |

## Workflow

Tutti i workflow hanno trigger **When an agent calls the flow** e nodo **Respond to the agent**, sono pubblicati e sincroni (risposta entro 100 secondi). `StatoOrdine` è quello creato per [Customer Care Assistant](../customer-care-assistant/lab-guide.md#workflow-statoordine).

- **Tracking**: input numero ordine ed email, chiamata al connettore del corriere, output stato e link.
- **PrezzoDisponibilita**: input codice prodotto, output prezzo e giacenza.
- **CreaCasoReso**: input ordine, motivo, email; crea una riga nella tabella Dataverse `Casi`, output numero caso.

## Escalation per sub-agent

Configurare **Escalate** su ciascun sub-agent se i team sono diversi (code distinte), altrimenti lasciare il default sull'agente primario.

## Test

- 10 conversazioni per sub-agent in **Evaluate** (per la demo `test/CS-010-domande.csv`).
- Test di routing: `Il pacco è arrivato rotto` deve andare a *ResiReclami*; `Quale modello per un ufficio piccolo?` a *ConsulenteProdotti*.
- Test negativi: prodotto inesistente, richiesta di sconto, ordine di un altro cliente.
- Pilota interno con il team supporto sul demo website.

## Pubblicazione e miglioramento

Pubblicare la web chat sul sito. Nelle prime 2 settimane rivedere ogni giorno le escalation e aggiornare la knowledge base. Misurare deflection, tempo di risposta e vendite assistite.

!!! warning "Pubblicazione della demo sul sito"
	Mostrare un avviso di demo con dati inventati, nella pagina e nel saluto dell'agente. Usare solo i dati del kit, un ambiente Power Platform separato dalla produzione e una casella di test per l'escalation. Ogni messaggio dei visitatori consuma Copilot Credits: impostare limiti di consumo e controllarli.

## Limiti

- Preview: verificare la disponibilità nella region del cliente.
- Le raccomandazioni dipendono dalla qualità delle schede prodotto.
- I canali social non sono coperti da questa guida: il Deploy di questo harness offre chat web e voce.

??? info "Documentazione ufficiale"
	- [Sub-agent](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/sub-agents-overview-customer-conversation)
	- [Istruzioni](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/authoring-instructions-customer-conversation)
	- [Foundry IQ su Customer Conversation](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/foundry-iq-connect-customer-conversation)

??? info "Contattaci"
	Gli agenti proposti sono pensati come **primi use case**, utili a prendere confidenza con gli strumenti **in modo pratico**.  Per avere un confronto approfondito, supporto diretto, o condividere del feedback, **consigliamo il contatto con il team** Computer Gross. Per conttarci fare riferimento alla pagina: [**concierge.computergross.it/contattaci**](https://concierge.computergross.it/contattaci/).
