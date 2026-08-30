# 2. "Rispondi al questionario NIS2" — servizio per le PMI fornitrici

**Verdetto: ticket più alto dell'idea #1, urgenza più forte, ma richiede più competenza tecnica.
È l'upgrade naturale dopo i primi clienti AI Act. Stesso canale, stessi clienti.**

---

## L'intuizione (questa è la parte fuori dagli schemi)

Tutti vendono NIS2 alle **20.000 organizzazioni obbligate**. Mercato affollato, ci sono già
le grandi società di consulenza, e tu non puoi competere.

Ma quelle 20.000 organizzazioni, per rispettare la norma sulla **sicurezza della catena di fornitura**,
stanno mandando **questionari di sicurezza, richieste di certificazione e nuove clausole contrattuali
ai loro fornitori**. Sono **decine di migliaia di PMI** che:

- **non sono obbligate** dalla legge → nessun consulente le sta cercando;
- **ricevono un PDF di 60 domande** da un cliente da cui dipende il 40% del fatturato;
- **non capiscono niente** di quel PDF;
- **hanno una scadenza contrattuale**, non normativa → la paura è concreta e immediata;
- se non rispondono, **perdono il contratto**.

Questo è il livello 2 del filtro anti-fuffa nella sua forma più pura: *non è compliance, è
mantenere un cliente da 500.000 €*. Il prezzo che accettano è tarato su quello, non sul tuo tempo.

## Perché adesso

- **D.lgs. 138/2024** in vigore dal 16 ottobre 2024, recepimento italiano della NIS2.
- **15 gennaio 2026**: l'obbligo di notifica degli incidenti diventa pienamente operativo.
- Durante il **2025 e 2026** le grandi aziende italiane (manifatturiero, automotive, energia,
  servizi professionali) hanno iniziato ad aggiornare i contratti di fornitura con clausole NIS2 —
  fenomeno già consolidato nei mercati anglosassone e tedesco, ora in rapida diffusione in Italia.
- L'**accelerazione è attesa nella seconda metà del 2026**, con l'avvicinarsi delle ispezioni ACN.
  Cioè: *ora*.

## Cosa vendi

**Prodotto d'ingresso — "Risposta al questionario" (1.500–3.500 €, 2 settimane)**
1. Leggi il questionario del cliente finale
2. Gap assessment sul fornitore (via form + richiesta documenti, tutto asincrono)
3. **Compili tu il questionario**, in modo difendibile — mai dichiarando il falso
4. Consegni: questionario compilato + lettera di accompagnamento + piano di rientro sui gap aperti

**Abbonamento — "Mantenimento" (200–500 €/mese)**
- Policy minime richieste (backup, accessi, incidenti, fornitori) tenute aggiornate
- Registro incidenti + procedura di notifica
- Formazione annuale al personale (riusa l'infrastruttura dell'idea #1)
- **Ri-compilazione del questionario ogni anno** — perché i clienti lo rimandano ogni anno
- Risposta ai questionari di **nuovi** clienti man mano che arrivano

Il rinnovo è strutturale: la catena di fornitura fa audit periodici. Non stai forzando l'abbonamento.

## Perché è asincrono

Il questionario è un documento. La raccolta è un form. La consegna è un PDF.
Zero necessità di essere in azienda, zero orari d'ufficio. Al massimo **una** call di 30 minuti
per contratto — che puoi mettere il sabato mattina.

## Il pezzo di coding

Qui il valore è enorme perché i questionari sono ripetitivi ma **non identici**:

- **Base di conoscenza delle risposte**: mappi le domande ricorrenti (ISO 27001, NIS2, questionari
  proprietari dei grandi gruppi) a risposte-modello parametrizzate sul profilo del fornitore
- **Matching automatico**: nuovo questionario in PDF → estrai le domande → proponi le risposte
  già validate → tu correggi solo le eccezioni
- Dal terzo cliente in poi il lavoro cala del 70%. Dal decimo, è un prodotto.

Questo è **il motivo per cui vinci contro un consulente umano**: lui rifà tutto ogni volta, tu no.

## Come li trovi (senza telefonare)

Il segnale è pubblico e cercabile:

1. **Chi sono i grandi obbligati** in un raggio di 100 km da te (manifatturiero, energia, sanità,
   logistica, alimentare, servizi digitali). Sono elencabili.
2. **Chi sono i loro fornitori**: bandi, albi fornitori pubblicati, sezioni "clienti/partner"
   sui siti delle PMI, LinkedIn, cataloghi di fiera, consorzi.
3. Email in due righe, con oggetto che è già la domanda che si stanno facendo:
   > *Oggetto: il questionario di sicurezza che vi ha mandato [Cliente Grosso]*
   > *"Se vi è arrivato un questionario NIS2 da un cliente e non sapete come rispondere:
   > ecco un esempio compilato per un'azienda come la vostra. Se vi serve, lo faccio io in 2 settimane."*

4. **Canale migliore in assoluto**: le **associazioni di categoria e i consorzi** (Confindustria
   territoriale, CNA, Confartigianato, consorzi di filiera). Un solo webinar registrato o un solo
   PDF distribuito dalla loro newsletter raggiunge centinaia di aziende senza una telefonata.

## Cosa devi sapere per farlo

Non serve essere un esperto di cybersecurity. Serve saper **tradurre** e **documentare**.
Percorso onesto: 40-60 ore di studio serale su
D.lgs. 138/2024 + misure minime ACN + ISO/IEC 27001 (struttura, non certificazione) + NIST CSF.
Se dopo 20 ore ti accorgi che ti annoia mortalmente, torna all'idea #1: la #2 richiede
che tu regga la lettura di norme per anni.

## Quando smette di funzionare

- L'onda dei **primi questionari** si esaurisce in 3-4 anni, quando la catena di fornitura si sarà
  assestata. Ma il **mantenimento annuale** resta: gli audit non finiscono mai.
- Rischio vero: **la standardizzazione**. Se arriva uno schema nazionale unico di attestazione
  per fornitori (probabile entro il 2028), il servizio si semplifica e il prezzo scende.
  Contromisura: essere già dentro con l'abbonamento quando succede.
- Rischio serio: **la responsabilità**. Se compili un questionario dichiarando misure che non
  esistono e il cliente subisce un incidente, sei nei guai. **Regola non negoziabile:
  dichiari solo ciò che è documentato, e i gap li scrivi come piano di rientro.** Un fornitore
  con gap dichiarati e un piano è accettabile; uno che ha mentito è fuori per sempre.

---

### Fonti
- [NIS2 per PMI italiane: obblighi, scadenze 2026 e costi — ESM Italia](https://www.esmitalia.it/blog-articolo.php?id=2458)
- [NIS2 Supply Chain: Obblighi per PMI Fornitori 2026 — ESM Italia](https://www.esmitalia.it/blog-articolo.php?id=2263)
- [NIS2 nel 2026: obblighi e scadenze per le PMI italiane — Nexsys](https://www.nexsys.it/guida-nis2-pmi-obblighi-scadenze-2026/)
- [NIS2 PMI italiane 2026: obblighi, sanzioni e scadenze — NextGenTool](https://www.nextgentool.it/nis2-pmi-italiane-obblighi-2026/)
- [Guida Completa all'Adeguamento NIS2 per PMI 2026 — BullTech](https://bulltech.it/blog/guida-adeguamento-nis2-pmi-2026)
