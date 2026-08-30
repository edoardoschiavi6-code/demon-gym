# 2. Recupero rimborsi e-commerce e spedizioni 💸

> Stessa meccanica dell'idea #1 — **si paga solo su quello che recuperi** — ma con una
> differenza decisiva: **qui gli errori si ripetono ogni mese**. Non sistemi un problema una volta:
> apri un rubinetto che continua a gocciolare per anni, e tu prendi una percentuale di ogni goccia.
>
> È l'idea più ricorrente del repository, ed è quella che si automatizza meglio.

---

## Il fatto da cui nasce tutto

Chi vende online perde soldi in modo **sistematico e invisibile**, per errori altrui:

**Da Amazon (venditori FBA)**
Merce persa nel magazzino, merce danneggiata da Amazon o dal corriere, unità distrutte senza
autorizzazione, resi mai rientrati ma rimborsati al cliente, resi instradati male, e
**commissioni addebitate in modo errato**. Sette categorie ufficiali di rimborso.

**Dai corrieri (qualsiasi e-commerce)**
Peso volumetrico calcolato male, supplementi zona applicati a zone che non lo sono, sovrapprezzi
carburante fuori tariffa, consegne oltre i tempi garantiti, giacenze addebitate per colpa loro,
spedizioni fatturate due volte.

Il venditore non se ne accorge **mai**, perché servirebbe riconciliare migliaia di righe
ogni mese e nessuno ha voglia di farlo.

## Prova che funziona

- Il riferimento di settore è che **l'1-3% del fatturato annuo FBA è recuperabile**.
  Per un venditore da 1 milione di dollari significa **10.000-30.000 $** fermi nei conti di Amazon,
  reclamabili **fino a 18 mesi indietro**.
- Il modello di prezzo è già standardizzato nel mercato: società specializzate applicano
  **il 15% sulle somme effettivamente recuperate, senza costi iniziali né abbonamento**,
  calcolato su quanto Amazon rimborsa davvero.
- Le sette categorie di reclamo sono documentate e la procedura è pubblica: non stai inventando
  un servizio, stai entrando in un mercato che esiste — ma che **in Italia è molto meno presidiato**
  che negli Stati Uniti.

## Perché è meglio dell'idea #1

| | Audit costi (#1) | Recupero rimborsi (#2) |
|---|---|---|
| Il problema si ripresenta? | No, si sistema e finisce | **Sì, ogni singolo mese** |
| Serve negoziare con qualcuno? | Sì, col fornitore | No, è una procedura |
| Automatizzabile? | In parte | **Quasi del tutto** |
| Ricorrenza | Da costruire | **Naturale** |
| Ticket | Alto, una volta | Medio, **all'infinito** |

Il venditore ti dà l'accesso una volta e tu prendi il 15% **per sempre**, ogni mese,
senza dover ricontrattare niente. Questo è il vero motivo per cui vale più dell'idea #1
nel lungo periodo — anche se all'inizio incassa meno.

## I numeri

Un venditore italiano medio-piccolo fa **300.000-800.000 €** all'anno su Amazon.

| Fatturato del cliente | Recuperabile (1,5%) | Tua quota al 15% |
|---|---|---|
| 300.000 € | 4.500 €/anno | **675 €/anno** |
| 800.000 € | 12.000 €/anno | **1.800 €/anno** |
| 2.000.000 € | 30.000 €/anno | **4.500 €/anno** |

**Più il primo recupero arretrato**, che è il colpo grosso: 18 mesi di errori accumulati
si reclamano tutti insieme, e su un cliente da 800.000 € possono essere **2.500-3.000 € di parcella
al primo mese**. Il primo mese paga sei mesi di lavoro.

Con **25 venditori** in gestione parli di **2.000-3.500 €/mese ricorrenti**, con un lavoro
che dopo l'automazione è di poche ore al mese in tutto.

## Perché è adatto proprio a te

- **Non c'è niente da vendere.** "Ti recupero soldi che Amazon ti deve, prendo il 15% di quello
  che arriva, se non arriva niente non paghi." Non esiste un'obiezione a questa frase.
- **È tutto asincrono**: report scaricati, righe riconciliate, reclami aperti a testo.
  Nessuna telefonata, mai.
- **I clienti sono raggiungibili per iscritto.** I venditori Amazon vivono in gruppi Facebook,
  forum, community. Non devi trovarli: sono radunati.
- **È il posto dove il tuo saper programmare vale di più.** Vedi sotto.

## Il pezzo di software (qui prendi il vantaggio)

Il concorrente umano riconcilia a mano e riesce a seguire 5 clienti. Tu ne segui 50:

1. **Riconciliazione automatica**: scarichi i report (inventario, resi, rimborsi, commissioni),
   incroci le righe, e fai emergere le discrepanze. È un problema di dati, non di commercio.
2. **Generatore di reclami**: ogni discrepanza diventa un caso già scritto, con ID, date e importi.
3. **Riconciliazione corrieri**: fatture del corriere contro spedizioni reali → trovi i sovrapprezzi.
   Questa parte funziona con **qualsiasi e-commerce**, non solo Amazon: mercato molto più grande.
4. **Report mensile al cliente in euro**: "questo mese ti ho recuperato 840 €".
   È l'unica cosa che serve per non essere mai disdetto.

Dal decimo cliente in poi il costo marginale è quasi zero. È un servizio che diventa un prodotto
senza che tu debba lanciare un prodotto.

## Il rischio vero

- **Dipendi da una piattaforma altrui.** Amazon può cambiare le regole dei rimborsi, ridurre
  la finestra dei 18 mesi, o stringere sui reclami automatizzati — **e periodicamente lo fa**.
  **Contromisura obbligatoria**: non fare solo Amazon. La parte **corrieri** è indipendente
  da Amazon, vale per ogni e-commerce, e nessuno può spegnertela.
- **Reclami troppo aggressivi possono danneggiare l'account del cliente.** Regola: solo reclami
  documentati e legittimi. Mai forzare la mano su casi dubbi: bruci il cliente e la tua reputazione
  in un colpo solo.
- **Accessi sensibili.** Ti serve entrare nel loro account venditore: chiedi sempre un utente
  con permessi limitati, mai la password del titolare. È anche un argomento di vendita.
- **Il primo cliente è il più difficile**, perché deve fidarsi di uno sconosciuto sui suoi conti.
  Risolvi facendo **il primo gratis al 100%**, in cambio del permesso di raccontare il numero.

---

### Fonti
- [Amazon FBA Reimbursement Guide 2026 — Eva](https://eva.guru/blog/amazon-fba-reimbursement/)
- [Amazon FBA Reimbursement Service – Free Audit — KwickMetrics](https://www.kwickmetrics.com/solutions/amazon/amazon-reimbursement-services)
- [Amazon FBA Reimbursement Guide 2026: Recover Lost Inventory — Novadata](https://novadata.io/resources/blog/amazon-reimbursement-guide)
- [Amazon Reimbursements: Recover What Amazon Owes You (2026) — EvolveAMZ](https://evolveamz.com/amazon-returns-reimbursements-guide/)
