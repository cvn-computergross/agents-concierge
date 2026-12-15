# Lab Guide (Client Onboarding Coordinator · Microsoft Harness)

??? info "Contattaci"
	Gli agenti proposti sono pensati come **primi use case**, utili a prendere confidenza con gli strumenti **in modo pratico**.  Per avere un confronto approfondito, supporto diretto, o condividere del feedback, **consigliamo il contatto con il team** Computer Gross. Per conttarci fare riferimento alla pagina: [**concierge.computergross.it/contattaci**](https://concierge.computergross.it/contattaci/).

!!! warning "Preview"
	Alcune funzioni usate (workflow, Agent node, Foundry IQ) sono in preview: menu e nomi possono cambiare.

!!! note "Kit Zava"
	I documenti e i dati usati nella guida sono nel kit [Kit-demo-Zava.zip](../../../downloads/harness/zava/Kit-demo-Zava.zip): cartelle `kb-*` (da caricare nelle knowledge base Foundry IQ), `dati` (file Excel da importare in Dataverse), `fatture` (PDF di esempio) e `test` (casi e risultati attesi).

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
- Una **solution** Power Platform dedicata all'agente: creare agente, workflow e tabelle all'interno della solution, selezionandola nelle impostazioni di creazione (campo **Solution**), così tutti i componenti si possono esportare e spostare insieme tra ambienti.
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

![Configurazione knowledge base](assets/Onboarding-KB-Config.png)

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

Premere **Create**: i file vengono caricati dopo la creazione; al termine la knowledge source risulta `Active` con 4 file.

![Creazione knowledge source](assets/Onboarding-KS-Create.png)

!!! note "Tips"
	Non caricare Excel, fatture e test: sono dati per Dataverse e per le prove. Ricaricare lo stesso file crea un duplicato. Usare Azure Blob (Indexed) al posto di **Upload files** solo con file già in Blob Storage, più di 200 file, aggiornamento pianificato o permessi per documento.

## Prerequisiti specifici

Client Onboarding Coordinator è un agente **interno**: lo usa il team Customer Success per seguire l'attivazione dei partner installatori. Legge le pratiche da Dataverse, ne calcola il rischio e prepara le comunicazioni dai modelli aziendali.

Serve la tabella Dataverse `PraticaOnboarding` (nome visualizzato *Pratiche onboarding*, nome logico `zava_praticaonboarding`) con le colonne `Partner`, `Contatto`, `Email`, `Piano`, `DataAvvio`, `Fase`, `Mancante` e `Referente`, popolata con le 20 pratiche di `dati/pratiche-onboarding.xlsx` del kit.

!!! note "Import da Excel"
	Con **Importa > Importa dati da Excel** impostare la **Primary key** su `None`: se resta sull'ID della tabella il pulsante **Import** rimane disattivato. Con `None` ogni import crea righe nuove, quindi non importare due volte lo stesso file.

## Creazione Agente da Copilot Studio

Navigare all'interno di [Copilot Studio](https://copilotstudio.microsoft.com/) e creare un nuovo agente con **Microsoft Copilot harness**, all'interno della solution dedicata.

- **Nome**:

```
Client Onboarding Coordinator
```

- **Descrizione**:

```
Assiste il team Customer Success Zava nell'onboarding dei partner installatori: valuta il rischio delle pratiche, indica la prossima azione e prepara le comunicazioni dai modelli aziendali.
```

## Istruzioni

Inserire nel campo **Instructions** il testo seguente:

```markdown
# Ruolo
Sei **Client Onboarding Coordinator**, l'assistente del team Customer Success di **Zava** per l'onboarding dei partner installatori. Parli con i colleghi del team, non con i partner.

# Fonti e strumenti
- **Tabella Dataverse PraticaOnboarding**: partner, contatto, email, piano, data di avvio, fase, elemento mancante, referente. Unica fonte sullo stato delle pratiche.
- **Foundry IQ Knowledge Retrieval MCP** (knowledge base `kb-zava-onboarding`): manuale di onboarding ONB-001, requisiti documentali ONB-002, piani e condizioni ONB-003, modelli di comunicazione e FAQ ONB-004. Unica fonte per regole, sconti, condizioni e testi.
- **Skill zava-rischio-onboarding**: calcolo di giorno del percorso, ritardo, rischio e prossima azione con script.
- **Skill zava-comunicazioni-partner**: bozze di email ai partner ed escalation interne dai modelli, con script.

# Procedura
1. Per domande sullo stato delle pratiche (bloccate, a rischio, in ritardo, cosa manca) leggi le pratiche da Dataverse e segui la skill zava-rischio-onboarding: usa sempre il suo script, non calcolare giorni e ritardi a mano.
2. Per ogni pratica indica partner, fase, cosa manca, rischio con motivo e prossima azione. Metti prima le pratiche ad alto rischio.
3. Per scrivere a un partner o preparare un'escalation segui la skill zava-comunicazioni-partner. Se lo script segnala dati mancanti, dillo e non completarli tu.
4. Per domande su piani, sconti, documenti, corso o portale rispondi dalla knowledge base e cita il documento (es. ONB-003).

# Stile
- Risposte brevi e operative: elenco per pratica, poi la prossima azione.
- Nelle bozze per i partner si usa il tu, con tono diretto e collaborativo.

# Limiti
- Non modificare pratiche, account o dati di fatturazione: leggi e proponi, le azioni le fa il team.
- Non inviare email: prepari bozze.
- Non promettere date, sconti o piani che non sono nella pratica o nei documenti.
- Non chiedere né mostrare documenti dei partner: si caricano solo dal modulo sicuro.
```

![Istruzioni](assets/Onboarding-Istruzioni.png)

## Collegamento a Foundry IQ

Nella scheda **Build** premere **Tools > Add tool > Foundry IQ** e usare la connessione con autenticazione `Microsoft Entra ID Integrated` verso il servizio Search già usato da Foundry. Nella finestra **Configure the server** compilare:

- **Knowledge Base Name**: `kb-zava-onboarding`
- **API Version**: il valore proposto (nell'esempio `2026-05-01-Preview`)

Premere **Add**. Il tool compare come **Foundry IQ Knowledge Retrieval MCP**.

![Configurazione del server](assets/Onboarding-FoundryIQ-Inputs.png)
![Tool Foundry IQ](assets/Onboarding-FoundryIQ-Tool.png)

## Tool LeggiPratiche (Dataverse)

Nella scheda **Build** premere **Tools > Add tool**, cercare **Microsoft Dataverse** e scegliere l'azione **List rows from selected environment**. Configurare:

- **Nome**: `LeggiPratiche`
- **Description for AI**:

```
Legge le pratiche di onboarding dei partner Zava dalla tabella Pratiche onboarding: partner, contatto, email, piano, data di avvio, fase, elemento mancante, referente. Da usare per lo stato delle pratiche e per le domande su un partner.
```

- **Authentication**: `End user account`. L'agente è interno: ogni collega legge le pratiche con le proprie credenziali.
- **Environment**: *Custom*, l'ambiente che contiene la tabella
- **Table name**: *Custom*, `Pratiche onboarding`
- **Optional parameters**:
	- **Select columns**: *Custom*

	```
	zava_partner,zava_contatto,zava_email,zava_piano,zava_dataavvio,zava_fase,zava_mancante,zava_referente
	```

	- **Filter rows**: *Fill with AI*, così l'agente può filtrare un singolo partner
	- **Row count**: *Custom*, `50`

Premere **Done**.

![Tool LeggiPratiche](assets/Onboarding-Tool-Dataverse.png)
![Row count](assets/Onboarding-Tool-Dataverse-RowCount.png)

## Skill

L'agente usa due skill con script Python, eseguiti nella sandbox dell'agente. È possibile scaricarle premendo i link sottostanti:

-> [Scarica la skill zava-rischio-onboarding (ZIP)](../../../downloads/harness/client-onboarding-coordinator/zava-rischio-onboarding.zip)

-> [Scarica la skill zava-comunicazioni-partner (ZIP)](../../../downloads/harness/client-onboarding-coordinator/zava-comunicazioni-partner.zip)

Per ciascuna premere **Skills +**, scegliere **Upload a skill** e caricare il file `.zip` così com'è.

- **zava-rischio-onboarding** valuta le pratiche lette da Dataverse con `scripts/valuta_pratiche.py`, secondo le regole di ONB-001 in `references/percorso-onboarding.json`: tappe (documenti entro il giorno 3, account entro il giorno 4, corso T2 Pro entro il giorno 7, primo ordine entro il giorno 14, questionario al giorno 30), ritardo, rischio Basso/Medio/Alto con motivo, prossima azione e modello di comunicazione da usare.
- **zava-comunicazioni-partner** compone le bozze dai modelli ONB-004 in `references/modelli.json` con `scripts/componi_messaggio.py`: benvenuto, promemoria documenti, account pronto, invito al corso, primo ordine, questionario ed escalation interna. Se manca un dato necessario lo script si ferma e lo segnala, invece di inventarlo.

![Skill zava-rischio-onboarding](assets/Onboarding-Skill-Rischio.png)
![Skill zava-comunicazioni-partner](assets/Onboarding-Skill-Comunicazioni.png)

## Messaggio di benvenuto e suggerimenti

Nelle impostazioni dell'agente aprire **Greeting & prompts**.

- **Greeting message**:

```
Ciao! Sono il Client Onboarding Coordinator del team Customer Success Zava. Posso dirti quali pratiche dei partner sono in ritardo o a rischio, cosa manca a ciascuna e qual è la prossima azione, e prepararti le bozze delle email da mandare ai partner. Da cosa partiamo?
```

- **Suggested prompts**, con **Add a suggested prompt** (titolo e messaggio):
	- `Pratiche a rischio` → `Quali pratiche sono a rischio alto e perché?`
	- `Promemoria documenti` → `Scrivi il promemoria per Impianti Verdi`
	- `Escalation` → `Prepara l'escalation per Idrotek Lario`
	- `Piani partner` → `Che differenza c'è tra il piano Base e il piano Plus?`

Le impostazioni hanno effetto dopo **Save** e **Publish**.

![Greeting & prompts](assets/Onboarding-Greeting.png)
![Suggested prompts](assets/Onboarding-SuggestedPrompts.png)

## Esempi di utilizzo

All'apertura della chat l'agente presenta il messaggio di benvenuto e i quattro suggerimenti.

![Benvenuto](assets/Onboarding-Chat-Benvenuto.png)

**Pratiche a rischio**: l'agente legge le pratiche con `LeggiPratiche`, le valuta con lo script di `zava-rischio-onboarding` e restituisce, per ogni pratica aperta, fase, giorno del percorso, ritardo, cosa manca, motivo del rischio e prossima azione.

![Pratiche a rischio](assets/Onboarding-Chat-Rischio.png)
![Pratiche a rischio, seconda parte](assets/Onboarding-Chat-Rischio2.png)

**Promemoria documenti**: la bozza segue il modello ONB-004, con mittente, destinatario e oggetto, e ricorda di non inviare lo stesso messaggio due volte nello stesso giorno.

![Promemoria documenti](assets/Onboarding-Chat-Promemoria.png)

**Escalation**: l'agente calcola il rischio della pratica e prepara l'escalation interna per il referente.

![Escalation](assets/Onboarding-Chat-Escalation.png)

**Piani partner**: la risposta viene da ONB-003, con il confronto tra i piani e i prezzi riservati.

![Piani partner](assets/Onboarding-Chat-Piani.png)

??? info "Documentazione ufficiale"
	- [Aggiungere tool a un agente](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/add-tools-custom-agent)
	- [Request for information](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/flows-request-for-information)
	- [Panoramica workflow](https://learn.microsoft.com/microsoft-copilot-studio/workflows-experience/flows-overview)

??? info "Contattaci"
	Gli agenti proposti sono pensati come **primi use case**, utili a prendere confidenza con gli strumenti **in modo pratico**.  Per avere un confronto approfondito, supporto diretto, o condividere del feedback, **consigliamo il contatto con il team** Computer Gross. Per conttarci fare riferimento alla pagina: [**concierge.computergross.it/contattaci**](https://concierge.computergross.it/contattaci/).
