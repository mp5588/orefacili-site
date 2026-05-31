# Sito statico Ore Facili

Questa cartella contiene il sito statico da pubblicare con GitHub Pages per ottenere URL pubblici da usare in Google Play Console.

## File inclusi

- `index.html`
- `privacy.html`
- `terms.html`
- `account-deletion.html`
- `styles.css`

Il sito non usa backend, analytics, cookie, form funzionanti o servizi esterni.

## Opzione A - repository separato

1. Crea un repository GitHub dedicato, ad esempio `orefacili-site`.
2. Carica il contenuto di `public-site/` nella root del repository.
3. Vai in `Settings > Pages`.
4. Seleziona `Deploy from a branch`.
5. Scegli branch `main` e folder `/root`.
6. Salva la configurazione.
7. Attendi il completamento della pubblicazione.

URL attesi:

- `https://NOMEUTENTE.github.io/orefacili-site/`
- `https://NOMEUTENTE.github.io/orefacili-site/privacy.html`
- `https://NOMEUTENTE.github.io/orefacili-site/account-deletion.html`

## Opzione B - stesso repository

1. Mantieni la cartella `public-site/` in questo repository.
2. Copia il contenuto su una branch dedicata oppure in una cartella supportata dalla configurazione Pages scelta.
3. Vai in `Settings > Pages`.
4. Configura sorgente, branch e cartella di pubblicazione.
5. Recupera gli URL pubblici generati.

## URL per Play Console

Usare questi URL pubblici dopo la pubblicazione:

- Privacy Policy: `https://NOMEUTENTE.github.io/orefacili-site/privacy.html`
- Cancellazione account: `https://NOMEUTENTE.github.io/orefacili-site/account-deletion.html`

Verificare sempre HTTPS, apertura da mobile e assenza di dati personali prima di inserire gli URL in Google Play Console.
