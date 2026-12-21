# Client Onboarding Coordinator (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

L'attivazione di un nuovo partner passa per molte tappe: documenti, account sul portale, corso tecnico, primo ordine, questionario. Quando il percorso è seguito a mano, i ritardi emergono tardi, i solleciti si scrivono ogni volta da zero e non è chiaro quali pratiche richiedono un intervento.

**Client Onboarding Coordinator** è l'assistente del team Customer Success per l'onboarding dei partner installatori. Legge le pratiche, calcola per ciascuna il giorno del percorso, il ritardo e il livello di rischio secondo il manuale aziendale, indica la prossima azione e prepara le bozze delle comunicazioni dai modelli approvati.

La soluzione è composta da:

- l'agente **Client Onboarding Coordinator**, costruito con il **Microsoft Copilot harness**;
- il tool **LeggiPratiche**, che legge la tabella Dataverse *Pratiche onboarding*;
- due **Skill** con script Python: *zava-rischio-onboarding*, che valuta rischio e prossima azione, e *zava-comunicazioni-partner*, che compone le email dai modelli senza inventare dati;
- una knowledge base **Foundry IQ** (`kb-zava-onboarding`) con manuale, requisiti documentali, piani e condizioni, modelli di comunicazione e FAQ.

!!! warning "Preview"
	Alcune funzioni usate (Foundry IQ, skill) sono in preview: menu e nomi possono cambiare.

## Soluzione

1. Il team chiede quali pratiche sono in ritardo o a rischio: l'agente legge le pratiche aperte da Dataverse
2. Lo script di *zava-rischio-onboarding* calcola giorno del percorso e ritardo rispetto alle tappe (documenti entro il giorno 3, account entro il giorno 4, corso entro il giorno 7, primo ordine entro il giorno 14, questionario al giorno 30) e assegna il rischio: alto per ritardi oltre 5 giorni, documenti obbligatori mancanti oltre il giorno 3 o nessun ordine dopo il giorno 14
3. Per ogni pratica l'agente indica cosa manca, il motivo del rischio e la prossima azione, con le pratiche più critiche in cima
4. Su richiesta prepara il promemoria per il partner o l'escalation interna dai modelli aziendali: se manca un dato, lo segnala invece di inventarlo
5. Le domande su piani, sconti, documenti e corso trovano risposta nella knowledge base, con il documento citato
6. L'agente non modifica pratiche e non invia email: legge, valuta e propone, le azioni restano al team

## Esempio di utilizzo

### Pratiche a rischio

I risultati si riferiscono alla data del 15/12/2026: lo script calcola giorni e ritardi rispetto al giorno in cui viene eseguito.

**Richiesta**

```
Quali pratiche sono a rischio alto e perché?
```

**Comportamento dell'agente**

1. Legge le pratiche con *LeggiPratiche* ed esclude quelle chiuse
2. Calcola il rischio con lo script: Idrotek Lario (nessun ordine dopo il giorno 14), Impianti Verdi (assicurazione RC mancante), Casa Calda Service (corso non prenotato da 8 giorni), Termoclima Aldini (visura e IBAN mancanti)
3. Per ciascuna indica la prossima azione e propone il modello di comunicazione da usare

![Pratiche a rischio](assets/Onboarding-Chat-Rischio.png)

### Promemoria per un partner

**Richiesta**

```
Scrivi il promemoria per Impianti Verdi
```

**Comportamento dell'agente**

1. Compone la bozza dal modello *Promemoria documenti*, con il nome del contatto e il documento mancante
2. Indica mittente, destinatario e oggetto, e ricorda di non inviare lo stesso messaggio due volte nello stesso giorno

![Promemoria documenti](assets/Onboarding-Chat-Promemoria.png)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
