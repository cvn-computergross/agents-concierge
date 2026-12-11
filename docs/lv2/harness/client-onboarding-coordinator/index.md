# Client Onboarding Coordinator (Microsoft Harness)

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**

## Panoramica

L'onboarding di un nuovo cliente o partner passa per molte tappe: documenti, account, formazione, verifiche. Se il percorso è seguito a mano, i passaggi si perdono e i ritardi emergono tardi.

**Client Onboarding Coordinator** guida i nuovi clienti in un percorso a tappe, invia le comunicazioni al momento giusto, avvia il provisioning, traccia l'avanzamento ed escala i blocchi. Combina un agente **Microsoft Copilot harness** con due **Workflow**.

La soluzione è composta da:

- l'agente **Client Onboarding Coordinator**, pubblicato in Teams per il team Customer Success;
- una knowledge base **Foundry IQ** (`kb-zava-onboarding`) con manuale, requisiti documentali, piani e modelli di comunicazione;
- le tabelle Dataverse **PraticaOnboarding** e **TaskOnboarding**;
- un workflow di **avvio** e un workflow **giornaliero**, con *Human review* per le azioni sensibili.

Obiettivi indicati dal catalogo: churn in onboarding -35%, time-to-value -50% (stime del catalogo).

!!! warning "Preview"
	Diverse funzioni usate sono in preview. La guida non è ancora stata eseguita in un tenant: validarla in un ambiente di sviluppo.

## Soluzione

1. Quando nel CRM arriva un nuovo cliente, il workflow di avvio crea pratica e task, invia l'email di benvenuto e, dopo l'approvazione dell'IT, avvia il provisioning
2. Ogni giorno un workflow elenca i task scaduti o in scadenza e chiede all'agente un promemoria personalizzato
3. Al primo ritardo scrive al cliente, al secondo avvisa l'owner, al terzo escala al responsabile
4. In Teams il team Customer Success chiede all'agente lo stato delle pratiche: fase, cosa manca, rischio con motivo e prossima azione

## Esempio di utilizzo

Scenario demo con dati inventati: attivazione degli installatori partner Zava (qui il "cliente" è l'azienda partner).

1. `Quali pratiche sono bloccate e perché?` → Impianti Verdi e Idrotek Lario in rischio alto
2. `Scrivi il promemoria per Impianti Verdi.` → bozza che chiede l'assicurazione RC mancante
3. Aggiunta di un nuovo partner → creazione automatica dei task

## Get started

→ **[Apri la guida tecnica](lab-guide.md)**
