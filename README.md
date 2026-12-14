# INSIST.

Sito istituzionale statico in HTML5, CSS3 e JavaScript vanilla, senza framework,
dipendenze npm o compilazione. Le quattro pagine sono realizzate, approvate e
pubblicate su https://insist-company.github.io/.

## Collegamenti ufficiali

- Sito INSIST.: https://insist-company.github.io/
- Applicazioni: https://insist-company.github.io/applicazioni/
- Sito STIPE: https://insist-company.github.io/stipe/
- STIPE su App Store: https://apps.apple.com/app/id6821166747
- STIPE su Google Play: https://play.google.com/store/apps/details?id=com.danieleceglia.stipe
- Email di contatto: insist.company26@gmail.com

## Repository e pubblicazione

- Organizzazione GitHub: `insist-company`.
- Repository: `insist-company.github.io`.
- Remote: https://github.com/insist-company/insist-company.github.io.git
- Dominio definitivo: https://insist-company.github.io/
- GitHub Pages: pubblicazione da `main`, cartella `/ (root)`.

I percorsi delle pagine e degli asset sono relativi e funzionano alla radice
del dominio. Il sito pubblicato è quello presente su `main`: ciò che arriva su
quel branch va online con GitHub Pages.

### Branch

- `main`: pubblicazione corrente.
- Sviluppo storico: `sviluppo-sito`, `aggiornamento-email` e
  `codex/aggiornamento-link-stipe`.
- Branch dedicati a singoli interventi: `cl-at-056-insist-applicazioni` e
  `cl-at-061-catalogo-applicazioni`.

## Struttura

- `index.html`: Home con Hero, Applicazioni, Servizi creativi, Esperienze e Contatti.
- `applicazioni/index.html`: catalogo compatto delle applicazioni, con la scheda
  di STIPE e i collegamenti ad App Store, Google Play e al sito STIPE.
- `servizi/index.html`: contenuti e comunicazione, video e multimedia, web e progetti digitali.
- `esperienze/index.html`: quattro progetti personali indipendenti.
- `assets/css/style.css`: font locale, palette e layout responsive.
- `assets/js/navigation.js`: menu mobile, con stato ARIA e chiusura tramite Escape.
  Senza JavaScript i collegamenti di navigazione restano disponibili.
- `assets/fonts/Rubik-Variable.ttf`: Rubik locale, usato nei pesi 400 e 700.
- `assets/fonts/OFL.txt`: licenza SIL Open Font License del font.
- `assets/images/insist/`: riferimento originale INSIST., non mostrato nella pagina.
- `assets/images/stipe/`: icona STIPE variante 01 (`stipe-icon-v01.svg`), usata
  in Home e Applicazioni; la precedente copia WebP è conservata, non usata.
- `assets/images/esperienze/`: originali ricevuti e copie WebP delle quattro copertine.
- `app-ads.txt`: file di servizio che dichiara Google come venditore pubblicitario autorizzato.
- `google80aef464aa0cbc6a.html`: file di servizio per la verifica del sito da parte di Google.

Gli originali dei sei asset sono conservati, compresi quelli inizialmente
consegnati nella cartella `esperienze/`. Per le copertine le pagine usano copie
WebP ottimizzate, senza deformare le immagini. I file `.gitkeep` esistenti sono conservati.
Gli originali non sono scaricati dal browser durante la normale navigazione.
I metadati macOS `.DS_Store` sono esclusi da Git tramite `.gitignore`,
senza eliminare i file locali.

## Anteprima locale

Dalla cartella del repository, con Python 3 disponibile:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Aprire http://127.0.0.1:8000/ e interrompere il server con Ctrl+C.
Le pagine interne sono raggiungibili a `/applicazioni/`, `/servizi/` e `/esperienze/`.

## Font e identità

Per i post INSIST. / STIPE, lo standard grafico approvato è conservato in
`STILE-POST-INSIST-STIPE.md` (materiale conservato solo in locale).
Il riferimento visivo originale è
`STIPE-1.0-carosello-revisione.zip` (materiale conservato solo in locale).
Consultare queste linee guida prima di creare nuovi post dello stesso genere.

Rubik proviene dal repository ufficiale Google Fonts:
https://github.com/google/fonts/tree/main/ofl/rubik
Il font e la licenza sono distribuiti localmente, senza servizi font esterni.
Il logotipo è testo `INSIST.` in Rubik Bold 700, senza sfondo, nero o bianco
secondo la superficie. Il PNG con fondo bianco rimane soltanto un riferimento.

## Contatti, contenuti e completamenti

WhatsApp usa il numero fornito per il progetto: https://wa.me/393455824448.
“Mandaci un’email” e i collegamenti “Email” scrivono a
insist.company26@gmail.com.
STIPE è disponibile per iPhone (App Store) e Android (Google Play). La pagina
Applicazioni rimanda alle due schede e al sito STIPE, che non fa parte di questo
repository, senza duplicarne supporto e privacy.
Le esperienze sono progetti personali, non lavori commissionati da clienti;
“Sono Onofrio da sop’a Zanghe” è ancora attivo.

Favicon e anteprima social sono in `assets/images/insist/`: sorgenti SVG
a tracciati e PNG, ricavati da Rubik Bold locale. L’immagine social condivisa
è `social-preview.png` (1200 × 630). Le quattro pagine includono Open Graph
e Twitter Card con URL assoluti del dominio definitivo. La favicon abbreviata «I.» è approvata e collegata alle quattro pagine:
`favicon-i.svg`, con alternative PNG a 16/32 px. La versione completa
«INSIST.» è conservata come variante non attiva.
Non sono presenti analytics, tracciamento, animazioni o dipendenze di terze parti.
