# Document Processing Analyst (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

Inserire a mano i dati delle fatture dei fornitori richiede tempo ed è soggetto a errori. Le anomalie più costose, come un totale che non torna, una fattura arrivata due volte o un IBAN cambiato all'improvviso, rischiano di passare inosservate fino al pagamento.

Le fatture che arrivano via email vengono lette dal workflow, che ne estrae i dati; **Document Processing Analyst** li valida secondo i regolamenti amministrativi aziendali. Le fatture corrette sono pronte per la registrazione in bozza; quelle con anomalie si fermano e arrivano al revisore competente, con l'esito e il motivo. Nessun pagamento parte in automatico.

La soluzione è composta da:

- il **Workflow** *DPA - Validazione fatture*, che intercetta le email, estrae i dati dei PDF con il nodo **Extract** e legge anagrafica fornitori e fatture già registrate da Dataverse;
- l'agente **Document Processing Analyst**, costruito con il **Microsoft Copilot harness**, che restituisce l'esito come dati strutturati;
- la **Skill** *zava-validazione-fatture* con script Python, che applica in modo deterministico tutti i controlli del regolamento;
- una knowledge base **Foundry IQ** (`kb-zava-documenti`) con regolamento fatture passive, gestione delle eccezioni, verifica IBAN e antifrode, archiviazione;
- una **card in Teams** per le fatture da rivedere.

!!! warning "Preview"
	Alcune funzioni usate (workflow, Agent node, Foundry IQ) sono in preview: menu e nomi possono cambiare.

## Soluzione

1. Arriva un'email con una fattura PDF in allegato: il workflow estrae numero, data, fornitore, partita IVA, IBAN, ordine di acquisto, importi e righe
2. Il workflow legge da Dataverse l'anagrafica del fornitore e le fatture già registrate, e passa tutto all'agente
3. Lo script della skill controlla totali, righe e IVA, confronta fornitore, partita IVA e IBAN con l'anagrafica, cerca i duplicati e verifica ordine di acquisto e soglie di approvazione
4. Per ogni anomalia indica chi interviene, in quanto tempo e con quale azione, e prepara la comunicazione di sospensione al fornitore, che resta nell'esito dell'agente: non viene salvata in Dataverse né inviata
5. L'esito viene salvato nella tabella *Documenti*; le fatture in revisione arrivano come card al canale Teams dell'amministrazione
6. Un IBAN diverso dall'anagrafica non viene mai accettato sulla base della sola fattura: l'agente segnala, non modifica l'anagrafica

## Esempio di utilizzo

### Fattura con IBAN diverso

**Evento**

Arriva un'email con oggetto `Fattura 2026/103` e in allegato il PDF della fattura del fornitore Plastiche Orione, che riporta un IBAN diverso da quello in anagrafica.

**Comportamento del sistema**

1. Il nodo *Extract* legge la fattura e il workflow recupera l'anagrafica di Plastiche Orione
2. Lo script rileva l'IBAN diverso e conferma che gli altri controlli sono superati: totale coerente, righe, partita IVA, ordine di acquisto, nessun duplicato
3. Esito **REVISIONE**, revisore *Responsabile amministrativo*, con verifica telefonica del fornitore a un recapito già in anagrafica (AMM-003)
4. La riga viene salvata in Dataverse e la card arriva nel canale *Fatture in revisione*

![Card in Teams](assets/Documenti-Card.png)

### Altri casi

- Fattura regolare → esito **OK**, pronta per la registrazione in bozza
- Totale diverso da imponibile più IVA → **REVISIONE**, richiesta di nota di credito o nuova fattura
- Totale oltre 5.000 euro → **REVISIONE**, approvazione del responsabile amministrativo
- Fattura oltre 1.000 euro senza ordine di acquisto → **REVISIONE**, all'Ufficio acquisti
- Stesso numero e stesso fornitore di una fattura già registrata → **REVISIONE** come duplicato

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
