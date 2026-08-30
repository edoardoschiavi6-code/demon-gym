# Archivio — Demon Gym

Il contenuto originale di questo repository: la landing page della palestra Demon Gym.

## Cosa ho fatto

Il file originale (`demon gym`, senza estensione) conteneva **HTML e CSS incollati uno dopo l'altro
nello stesso file**: il CSS iniziava dopo `</html>`, quindi il browser non lo applicava mai e
il `<link rel="stylesheet" href="style.css">` puntava a un file che non esisteva.
**La pagina era senza stile.**

L'ho separato in due file corretti:

- `index.html` — il markup
- `style.css` — gli stili, ora effettivamente collegati e funzionanti

## Perché non l'ho cancellato

È il primo template vendibile dell'[idea #3](../../idee/03-siti-in-abbonamento.md):
una landing page a pagina singola con sezione hero, servizi, contatto WhatsApp.
Cambiando colori, testi e foto diventa in mezz'ora il sito di una palestra, di una
scuola di arti marziali, di un centro fitness o di un personal trainer.

Serve giusto qualche ritocco prima di venderla: responsive per il mobile, un tag `<title>`
e una `<meta description>` decenti, i dati aziendali nel footer.

Il numero WhatsApp nel file è un segnaposto (`391234567890`).
