# SIDRA – website

De website voor SIDRA cider. Het is één pagina (`index.html`) die gratis online staat via GitHub Pages.

## Online zetten met GitHub Pages

1. Maak een (gratis) account aan op github.com.
2. Klik rechtsboven op **+** → **New repository**. Noem hem bijvoorbeeld `SIDRA`, kies **Public** en klik **Create repository**.
3. Klik op **uploading an existing file** en sleep `index.html`, `CNAME` en `README.md` erin. Klik **Commit changes**.
4. Ga naar **Settings** → **Pages**. Kies bij *Source* **Deploy from a branch**, branch **main**, map **/ (root)**, en klik **Save**.
5. Controleer dat bij **Custom domain** `sidra-amsterdam.nl` staat (dat komt uit het bestand `CNAME`).

## Domein koppelen: sidra-amsterdam.nl

Log in bij de partij waar je het domein hebt gekocht (bijv. TransIP, Mijndomein, Hostnet) en zoek de **DNS-instellingen**. Verwijder bestaande A-records voor `@` en zet deze records erin:

| Type  | Naam  | Waarde                    |
|-------|-------|---------------------------|
| A     | @     | 185.199.108.153           |
| A     | @     | 185.199.109.153           |
| A     | @     | 185.199.110.153           |
| A     | @     | 185.199.111.153           |
| AAAA  | @     | 2606:50c0:8000::153       |
| AAAA  | @     | 2606:50c0:8001::153       |
| AAAA  | @     | 2606:50c0:8002::153       |
| AAAA  | @     | 2606:50c0:8003::153       |
| CNAME | www   | JOUWNAAM.github.io.       |

Vervang `JOUWNAAM` door je GitHub-gebruikersnaam. Laat MX-records (e-mail) staan zoals ze zijn.

Het kan een paar uur duren voordat dit werkt (soms tot 24 uur). Zet daarna in **Settings → Pages** het vinkje **Enforce HTTPS** aan, zodat je site op `https://sidra-amsterdam.nl` draait.

Tip: verifieer het domein ook in je GitHub-account (**Settings → Pages → Add a verified domain**), zodat niemand anders het aan zijn eigen GitHub-site kan koppelen.

## E-mail

De site toont `info@sidra-amsterdam.nl`. Dat adres moet je wel zelf aanmaken bij je domeinpartij of een maildienst.

## Betalen instellen (Stripe of Mollie)

1. Maak een account aan bij Stripe (stripe.com) of Mollie (mollie.com) en zet iDEAL aan.
2. Maak een product "SIDRA Cider" met een **Payment Link** per pakket (1 fles, 6, 12). Laat het adres van de klant verplicht invullen.
3. Kopieer de links naar `index.html`, in het blok `PAKKETTEN` onderaan het bestand.

## Wat je nog moet aanpassen in `index.html`

Zoek naar deze plekken (staan bovenaan en onderaan het bestand):

- `PAKKETTEN`: namen, prijzen en betaallinks
- `EMAIL` en `KVK`: je e-mailadres en KvK-nummer
- `33 cl` en `5,5% alc.`: inhoud en alcoholpercentage
- de tekst bij "Het verhaal achter SIDRA"
- kleuren: de variabelen bij `:root` bovenaan
- foto: vervang de getekende fles door `<img src="fles.jpg" alt="Fles SIDRA cider">` en upload `fles.jpg` mee

## Let op: alcohol online verkopen

De Alcoholwet verplicht een leeftijdscontrole **vóór de aankoop én bij de bezorging**. De "Ben je 18+?"-knop op de site is alleen een toegangsvenster; als echte controle bij aankoop telt dat waarschijnlijk niet. Kijk op ondernemersplein.overheid.nl ("leeftijdscontrole bij alcohol verkopen op afstand") en de NVWA-site wat precies nodig is, bijvoorbeeld een leeftijdscheck via iDIN of een bezorgdienst met leeftijdscontrole.
