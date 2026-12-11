# Document Processing Analyst (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Inserire a mano i dati di fatture, ricevute e contratti richiede tempo ed è soggetto a errori; le anomalie (totali sbagliati, duplicati, IBAN cambiati) rischiano di passare inosservate.

**Document Processing Analyst** estrae i dati dai documenti, li valida, li scrive nel sistema di destinazione e manda le eccezioni a un revisore. È un **Workflow** di Copilot Studio con nodi *Classify* ed *Extract*, che richiama un agente **Microsoft Copilot harness** per le regole descrittive.

La soluzione è composta da:

- un workflow con **Classify node** ed **Extract node**;
- controlli deterministici (*Condition*) su totali e duplicati;
- l'agente **Validatore**, con knowledge base **Foundry IQ** (`kb-zava-documenti`) sui regolamenti delle fatture passive;
- la **revisione umana** con *Request for information*;
- la tabella Dataverse **Documento** per l'audit.

Obiettivo indicato dal catalogo: da 20 a 4 minuti per documento.

!!! warning "Preview"
	Diverse funzioni usate sono in preview. La guida non è ancora stata eseguita in un tenant: validarla in un ambiente di sviluppo.

## Soluzione

1. Un nuovo file nella libreria (o una mail con allegato) avvia il workflow; il documento viene classificato e quelli di tipo *Altro* vanno in revisione
2. Il nodo *Extract* estrae i campi secondo lo schema della fattura
3. Controlli aritmetici e duplicati sono deterministici; le regole descrittive le applica *Validatore*, che risponde con esito `OK` o `REVISIONE`, motivi e regole citate
4. Le eccezioni vanno a un revisore, che approva o scarta
5. Se il documento è OK o approvato, la registrazione viene creata come bozza; nessun pagamento automatico

## Esempio di utilizzo

Scenario demo con dati inventati: l'amministrazione riceve fatture dai fornitori; quelle corrette passano, le anomale si fermano. Le 6 fatture fac-simile del kit, caricate in ordine:

1. `01-regolare` → registrata
2. `02-totale-errato` → revisione, totale non coerente
3. `03-iban-diverso` → revisione, IBAN diverso
4. `04-sopra-soglia` → approvazione per importo
5. `05-senza-ordine` → revisione
6. `06-duplicato` → bloccata come duplicato della 01

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
