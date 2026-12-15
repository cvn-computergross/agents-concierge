# Lab Guide (Client Onboarding Coordinator · Microsoft Harness)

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

1. Fare login all'interno del portale [aka.ms/PowerAppsDevPlan](https://aka.ms/PowerAppsDevPlan)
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

- **Name**: `kb-zava-onboarding`
- **Description** (da usare anche come descrizione del tool Foundry IQ in Copilot Studio):

```
Programma partner installatori Zava: tappe dal giorno 0 al 30, criteri di rischio, documenti obbligatori, piani Base e Plus, modelli di email e FAQ. Usala per valutare una pratica, indicare la prossima azione e scrivere ai partner.
```

- **Chat completions model**: `gpt-5-nano`
- **Retrieval reasoning effort**: `Low`. Con effort *Minimal* le retrieval instructions non vengono usate.
- **Retrieval instructions**:

```
Includi nella query la fase o l'elemento richiesto (documenti, account, corso, primo ordine, questionario, piano Base o Plus). Per testi da inviare cerca il modello di comunicazione corrispondente.
```

- **Advanced settings**: valori predefiniti.


!!! note "Tips"
	Se *Microsoft Retriever 1* dà l'errore `Agentic retrieval is not available in this region`, usare `gpt-5-nano`.

### Knowledge source

**Upload files**, cartella `kb-onboarding` del kit (4 file):

- **Name**: `ks-zava-onboarding`
- **Description**:

```
Manuale di onboarding dei partner, requisiti documentali, piani e condizioni, modelli di comunicazione e FAQ.
```

- **Embedding model**: `text-embedding-3-small`

!!! note "Tips"
	Non caricare Excel, fatture e test: sono dati per Dataverse e per le prove. Ricaricare lo stesso file crea un duplicato. Usare Azure Blob (Indexed) al posto di **Upload files** solo con file già in Blob Storage, più di 200 file, aggiornamento pianificato o permessi per documento.

## Prerequisiti specifici

- CRM con evento di nuovo cliente (Dynamics 365, Salesforce, HubSpot o Dataverse).
- Processo di onboarding scritto, con tappe e responsabili.
- Template email approvati.

## Mappa del percorso

Esempio di percorso. Per la demo usare le tappe del manuale del kit.

| Giorno | Tappa | Azione | Responsabile | Blocco se |
| --- | --- | --- | --- | --- |
| 0 | Benvenuto | Email e checklist | automatico | email respinta |
| 1 | Dati e documenti | Richiesta modulo | cliente | mancanti al giorno 3 |
| 3 | Account | Provisioning | IT | non creato in 24h |
| 7 | Formazione | Invito sessione | CS | non prenotata |
| 14 | Primo valore | Verifica utilizzo | CS | nessun accesso |
| 30 | Chiusura | Survey | automatico | voto basso |

## Tabelle Dataverse

- `PraticaOnboarding`: `Cliente`, `Contatto`, `Piano`, `DataAvvio`, `Fase`, `Stato`, `Owner`.
- `TaskOnboarding`: `Pratica`, `Tappa`, `Scadenza`, `Esito`.

Per la demo importare `dati/pratiche-onboarding.xlsx` del kit (20 pratiche, 4 aperte).

## Creazione Agente da Copilot Studio

Navigare all'interno di [Copilot Studio](https://copilotstudio.microsoft.com/) e creare un nuovo agente con **Microsoft Copilot harness**.

- **Nome**:

```
Client Onboarding Coordinator
```

## Istruzioni

```
Assisti il team Customer Success e prepari le comunicazioni di onboarding.
Per una pratica: leggi fase e task, indica cosa manca, il rischio (basso, medio, alto) con motivo e la prossima azione.
Quando scrivi al cliente usa i template e solo informazioni della knowledge base. Non promettere date non presenti nella pratica.
Non modificare account o dati di fatturazione.
```

## Tool

### Foundry IQ

In **Build > Tools > Foundry IQ** selezionare **Create new connection**:

- **Endpoint**: URL del servizio Search (pagina *Panoramica* nel portale Azure).
- **Autenticazione**: `Microsoft Entra ID Integrated`.
- Selezionare la knowledge base e, nella descrizione del tool, usare la *Description* della knowledge base.

!!! note "Tips"
	Il proprio account deve avere *Search Index Data Reader* sul servizio Search, altrimenti l'elenco delle knowledge base è vuoto. Ogni agente può avere una sola connessione Foundry IQ: per questo una knowledge base può raggruppare più knowledge source.

Selezionare `kb-zava-onboarding`.

### Dataverse

Aggiungere il connettore Dataverse per la lettura di pratiche e task.

Pubblicare l'agente in Teams per il team Customer Success. Prompt di prova:

```
Quali pratiche sono bloccate e perché?
```

## Workflow di avvio

1. Trigger: nuovo cliente nel CRM (o nuova riga Dataverse).
2. Creare la pratica e i task con le scadenze della tabella del percorso.
3. Inviare l'email di benvenuto da mailbox condivisa.
4. Provisioning: chiamare il connettore del servizio. Prima, per le azioni sensibili, inserire **Human review > Request for information** con campo Sì/No assegnato all'IT.
5. Avvisare l'owner in Teams.

## Workflow giornaliero

1. Trigger pianificato.
2. Elencare i task scaduti o in scadenza.
3. Per ciascuno, **Agent node** su `Client Onboarding Coordinator` per scrivere il promemoria personalizzato.
4. Primo ritardo: promemoria al cliente. Secondo: avviso all'owner. Terzo: escalation al responsabile.
5. Aggiornare lo stato.

## Chat per il cliente (opzionale, fase 2)

Creare un agente Customer Conversation con la stessa knowledge base (solo contenuti pubblicabili) e il tool **Escalate**. Per mostrare al cliente lo stato della sua pratica serve l'autenticazione.

## Test e go-live

- Simulare 5 clienti: percorso regolare, documenti mancanti, provisioning fallito, email respinta, cliente che chiede di annullare.
- Verificare che nessuna email parta due volte.
- Pilota con i primi 10 clienti, con approvazione manuale delle email per la prima settimana.
- Misurare time-to-value, tasso di completamento, follow-up manuali.

Per la demo usare i casi di `test/CS-005-domande.csv` e inviare le email solo a caselle di test.

!!! warning "Demo sul sito"
	Questo agente lavora su dati interni e approvazioni: non esporlo a visitatori anonimi. Sul sito usare una pagina di esempio con video o screenshot (input, passaggi, risultato).

## Limiti

- *Request for information* usa Outlook e solo utenti del tenant: non è adatto a raccogliere dati dal cliente.
- Il valore dipende dalla chiarezza del processo: se le tappe non sono definite, partire da quelle.

??? info "Documentazione ufficiale"
	- [Aggiungere tool a un agente](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/add-tools-custom-agent)
	- [Request for information](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/flows-request-for-information)
	- [Panoramica workflow](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/flows-overview)

??? info "Contattaci"
	Gli agenti proposti sono pensati come **primi use case**, utili a prendere confidenza con gli strumenti **in modo pratico**.  Per avere un confronto approfondito, supporto diretto, o condividere del feedback, **consigliamo il contatto con il team** Computer Gross. Per conttarci fare riferimento alla pagina: [**concierge.computergross.it/contattaci**](https://concierge.computergross.it/contattaci/).
