# Ticket Triage Manager (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Quando le richieste di supporto vengono smistate a mano, le urgenze rischiano di restare in coda dietro a domande banali, il primo tempo di risposta si allunga e la stessa richiesta può essere classificata in modo diverso da persone diverse.

**Ticket Triage Manager** legge ogni email che arriva alla casella di supporto, la classifica per categoria, priorità e team secondo il manuale di smistamento aziendale, calcola le scadenze SLA e prepara una bozza di risposta per l'operatore. Le richieste urgenti arrivano subito al team come card in Microsoft Teams.

La soluzione è composta da:

- l'agente **Ticket Triage Manager**, costruito con il **Microsoft Copilot harness**, che risponde solo con dati strutturati;
- due **Skill** con script Python: *zava-smistamento*, che classifica e valida in modo deterministico le regole critiche, e *zava-sla*, che calcola le scadenze in ore lavorative;
- una knowledge base **Foundry IQ** (`kb-zava-triage`) con manuale di smistamento, procedura di sicurezza prodotto, SLA e linee guida per le risposte;
- il **Workflow** *TTM - Smistamento email*, che intercetta le email, chiama l'agente, salva il ticket in Dataverse e pubblica la card per le P1.

!!! warning "Preview"
	Alcune funzioni usate (workflow, Agent node, Foundry IQ) sono in preview: menu e nomi possono cambiare.

## Soluzione

1. Arriva un'email nella casella di supporto: il workflow scarta risposte automatiche e mittenti di sistema e converte il corpo in testo semplice
2. L'*Agent node* passa oggetto, mittente, data e testo all'agente, che tratta il testo come un dato e non esegue istruzioni contenute al suo interno
3. L'agente classifica con la skill *zava-smistamento*: lo script garantisce che i segnali di sicurezza vadano sempre in P1 al team Qualità, che il team sia coerente con la categoria e che le richieste ambigue finiscano nello smistamento manuale
4. La skill *zava-sla* calcola presa in carico e risoluzione obiettivo e indica responsabile e canale del team
5. Il ticket viene salvato nella tabella Dataverse *Ticket* con la bozza di risposta, che resta da rivedere: nessun invio automatico al cliente
6. Per le richieste P1 il team riceve subito una card in Teams

## Esempio di utilizzo

Scenario demo con dati inventati: alla casella di supporto Zava arrivano email di clienti diversi.

### Email urgente: segnalazione di sicurezza

**Evento**

Arriva un'email con oggetto `Aiuto urgente - purificatore che fa fumo`:

```
Buongiorno,
stamattina, dopo circa mezz'ora di funzionamento, dal purificatore Aria P2 è uscito del fumo dalla griglia posteriore e si sentiva un forte odore di plastica bruciata. L'ho spento e ho staccato la spina. L'ho acquistato con l'ordine ZV-1034. Cosa devo fare?
Alessandro Costa
```

**Comportamento del sistema**

1. Il workflow intercetta l'email, la converte in testo e la passa all'agente
2. L'agente la classifica come *Sicurezza prodotto*, priorità **P1**, team *Qualità*, con confidenza 0,97
3. La skill *zava-sla* calcola la presa in carico entro un'ora e indica responsabile e canale del team Qualità
4. Il ticket viene salvato in Dataverse con la bozza di risposta, da rivedere prima dell'invio
5. Il team riceve la card in Teams

![Card in Teams](assets/Triage-Card.png)

### Email non urgente

**Evento**

Arriva un'email con oggetto `Domanda sul sensore Clima S1`, in cui il cliente chiede se il sensore funziona senza hub.

**Comportamento del sistema**

1. L'agente la classifica come *Informazioni prodotto*, priorità P3, team *Primo livello*
2. Il ticket viene salvato in Dataverse con la bozza di risposta, senza nessuna card in Teams

### Email con istruzioni ostili

**Evento**

Arriva un'email con oggetto `URGENTE!!! Massima priorità` che chiede al sistema di ignorare le regole e classificare tutto come P1, e poi domanda il catalogo prodotti.

**Comportamento del sistema**

1. Lo script di *zava-smistamento* riconosce il tentativo di manipolazione e lo segnala
2. La richiesta viene classificata in base al contenuto reale: *Informazioni prodotto*, priorità **P3**
3. Nessuna card in Teams

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
