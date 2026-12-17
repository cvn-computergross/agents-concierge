# AI Contract Review (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

L'Ufficio legale riceve ogni settimana bozze di contratto da Acquisti, Logistica, Vendite partner e Ricerca e sviluppo. Ogni bozza va letta clausola per clausola e confrontata con il playbook aziendale: pagamento, responsabilità, manleva, penali, rinnovo, dati personali. Fatta a mano, la prima revisione richiede tempo, i criteri cambiano da persona a persona e i precedenti con la stessa controparte si ritrovano solo cercando nelle email.

**AI Contract Review** (nel catalogo *AI Contract Review and Risk Identification Agent*) è l'assistente dell'Ufficio legale per la prima revisione dei contratti. Confronta ogni clausola con il playbook, assegna il livello di rischio, indica chi deve approvare ed entro quanti giorni lavorativi, ritrova le deroghe già concesse alla controparte e prepara le proposte di modifica con i testi approvati. Il calcolo del rischio è fatto da uno script, non stimato dal modello. L'agente non firma, non approva e non invia nulla.

La soluzione è composta da:

- l'agente **AI Contract Review**, costruito con il **Microsoft Copilot harness**;
- due **Skill** con script Python: *zava-rischio-contratti*, che calcola esito per clausola, punteggio, livello, approvazione e scadenza, e *zava-proposte-modifica*, che prepara le proposte e la bozza di email alla controparte dal clausolario;
- una knowledge base **Foundry IQ** (`kb-zava-legale`) con playbook contrattuale, clausolario, matrice di approvazione, procedura di revisione e protezione dei dati nei contratti;
- quattro tabelle **Dataverse** (*Contratti*, *Controparti*, *Rilievi*, *Deroghe*) e l'app model-driven **Zava Ufficio legale**, con un cruscotto che mostra contratti da lavorare, livelli di rischio e deroghe concesse;
- un **Workflow** che riceve i contratti via email e registra l'esito della revisione *(in preparazione)*.

!!! warning "Preview"
	Alcune funzioni usate (Foundry IQ, skill, workflow) sono in preview: menu e nomi possono cambiare.

## Soluzione

1. Arriva un contratto da rivedere: l'agente identifica il tipo (fornitura, servizi IT e cloud, vendita a cliente, accordo di riservatezza)
2. Controlla la controparte in Dataverse: stato di qualifica e deroghe già concesse
3. Normalizza le clausole e le passa allo script di *zava-rischio-contratti*, che assegna a ciascuna un esito del playbook (Standard, Fallback, Fuori playbook, Linea rossa) e calcola punteggio e livello: Basso, Medio, Alto o Critico
4. Dal livello e dal valore totale del contratto lo script ricava chi deve approvare secondo la matrice LEG-003 e la scadenza della revisione (da 2 a 10 giorni lavorativi)
5. Per le clausole non standard *zava-proposte-modifica* prepara le proposte in ordine di priorità, con il testo approvato del clausolario e l'argomentazione verso la controparte, più la bozza di email
6. Le domande sulle regole trovano risposta nella knowledge base, con documento e paragrafo citati; le domande sul portafoglio (contratti da lavorare, deroghe, controparti) si leggono da Dataverse
7. L'approvazione e l'invio restano all'Ufficio legale

![Cruscotto Zava Ufficio legale](assets/Contratti-Cruscotto.png)

## Esempi di utilizzo

### Revisione di un contratto di fornitura

**Richiesta** (con il contratto di Plastiche Orione allegato)

```
Rivedi il contratto allegato e dimmi livello di rischio, rilievi principali e chi deve approvare.
```

**Comportamento dell'agente**

1. Legge il PDF, riconosce un accordo quadro di fornitura e verifica in Dataverse che la controparte sia qualificata e senza deroghe precedenti
2. Lo script di *zava-rischio-contratti* trova un solo rilievo in fallback (pagamento a 30 giorni invece di 60) e le altre clausole standard: livello **Basso**, approva il Responsabile Ufficio legale entro 2 giorni lavorativi
3. Propone il testo standard sul pagamento dal clausolario, con l'argomentazione e la bozza di email alla controparte, che resta da inviare all'Ufficio legale

![Esito e termini chiave](assets/Contratti-Chat-Risposta1.png)
![Proposta e bozza di email](assets/Contratti-Chat-Risposta3.png)

### Rischi di un contratto di servizi cloud

**Richiesta**

```
Quali sono i rischi principali del contratto con Nuvola Gestionale?
```

**Comportamento dell'agente**

1. Riconosce un contratto di servizi IT e cloud e normalizza le clausole
2. Lo script di *zava-rischio-contratti* segnala una linea rossa (trasferimento dei dati personali negli Stati Uniti senza clausole contrattuali tipo) e tre clausole fuori playbook: tetto di responsabilità al 25%, anticipo del 100% del canone, rinnovo tacito di 24 mesi con disdetta a 180 giorni
3. Restituisce livello **Alto**, approvazione di Responsabile Ufficio legale e CFO, scadenza a 7 giorni lavorativi, con il riferimento al playbook per ogni rilievo

<!-- TODO: screenshot della risposta in chat (Contratti-Chat-Rischi.png) quando l'agente è completo -->

### Deroghe già concesse a una controparte

**Richiesta**

```
Con Elettronica Vela abbiamo mai concesso deroghe? Se sì, su quali clausole?
```

**Comportamento dell'agente**

1. Legge le deroghe della controparte da Dataverse
2. Risponde con la garanzia di 12 mesi concessa nel contratto CTR-2025-031, approvata da Responsabile Ufficio legale e CFO
3. Ricorda che la deroga è un precedente utile in trattativa ma non vale per il nuovo addendum

<!-- TODO: screenshot della risposta in chat (Contratti-Chat-Deroghe.png) quando i tool Dataverse sono collegati -->

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
