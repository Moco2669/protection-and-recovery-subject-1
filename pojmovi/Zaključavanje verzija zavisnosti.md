---
tip: pojam
aliases: [dependency pinning, pinning]
izvor: 'pip dokumentacija, Secure installs (hash-checking mode): https://pip.pypa.io/en/stable/topics/secure-installs/; npm Docs, package-lock.json (integrity) i npm ci: https://docs.npmjs.com/cli/configuring-npm/package-lock-json; OpenSSF Scorecard, Pinned-Dependencies: https://github.com/ossf/scorecard/blob/main/docs/checks.md#pinned-dependencies; CISA, tj-actions/changed-files supply chain compromise, CVE-2025-30066 (2025): https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-github-action-cve-2025-30066'
status: predlog
sloj: jezgro
---
# Zaključavanje verzija zavisnosti (dependency pinning)

## Definicija
Zaključavanje verzija zavisnosti je [[Tehnička kontrola|tehnička]] i [[Preventivna kontrola|preventivna kontrola]] u kojoj se za svaku direktnu i tranzitivnu [[Softverska zavisnost|zavisnost]] unapred zapiše tačna verzija, tako da menadžer paketa pri svakoj izgradnji instalira baš te verzije, a ne one koje bi sam izabrao.

## Primer
Programeri [[Fakturis|Fakturisa]] navode direktne zavisnosti u datoteci `requirements.in`. Alat `pip-compile --generate-hashes` iz nje pravi `requirements.txt`, sa tačnim verzijama svih tranzitivnih zavisnosti i, uz to, hešom svakog paketa, na primer:

```
fakturis-pdf==1.4.2 \
    --hash=sha256:3f1c…
requests==2.32.3 \
    --hash=sha256:70761c…
```

CI cevovod instalira komandom `pip install --require-hashes -r requirements.txt`. Kada napadač objavi `fakturis-pdf` 99.0.0 na PyPI ([[Napad zabunom zavisnosti]]), `pip` ga ne preuzima, jer je zapisana verzija 1.4.2; za to je dovoljno zaključavanje verzije. Kada bi neki posrednik isporučio izmenjen paket verzije 1.4.2, zaključana verzija to ne bi otkrila, ali bi provera heša: heš se ne bi poklopio i instalacija bi se prekinula.

Kontraprimer: `requests>=2.31` nije zaključavanje, nego opseg; svaka izgradnja može da preuzme drugu verziju. `requests==2.32.3` bez heša zaključava verziju, ali ne i sadržaj.

## Napomene
- **Zaključavanje verzije i provera heša.** Zaključavanje određuje *koja* verzija se instalira, ali ne potvrđuje da je sadržaj te verzije onaj koji je zapisan. To radi provera integriteta sadržaja: uz verziju se zapisuje [[Kriptografska heš funkcija|heš]] očekivanog paketa, a menadžer paketa odbija svaki paket čiji se heš ne poklapa (`pip --require-hashes`, polje `integrity` u npm-u). Provera heša nema zasebnu belešku. Obično se zapisuje u istoj datoteci i preporučuje uz zaključavanje.
- **Datoteka zaključavanja (lock file)** je mesto gde se ovo zapisuje: `requirements.txt` sa hešovima, `poetry.lock`, `package-lock.json` (polje `integrity`, SHA-512). U npm-u `npm ci` instalira tačno po datoteci zaključavanja, a `npm install` je može promeniti.
- **Šta štiti.** Sprečava da se paket promeni neprimećeno između dve izgradnje: nova zlonamerna verzija postojećeg paketa, paket iz pogrešnog registra, a uz proveru heša i izmenjen sadržaj iste verzije. Svaka promena zavisnosti postaje izmena datoteke u [[Repozitorijum izvornog koda|repozitorijumu]] i prolazi pregled.
- **Šta ne štiti.** Ako je zaključan paket već bio zlonameran ili ranjiv kada je zapisan, zaključavanje to čuva. Ne štiti ni od [[Kompromitovanje izgradnje|kompromitovanja izgradnje]], jer napadač na sistemu za izgradnju može da zaobiđe proveru.
- **Cena.** Zaključane verzije se ne ažuriraju same, pa ni ispravke ranjivosti ne stižu same. Zato zaključavanje ide uz [[Analiza sastava softvera|analizu sastava]] i alat koji predlaže ažuriranja (Dependabot, Renovate). Ažuriranje je svesna izmena, sa pregledom.
- **Ne samo paketi.** Isto važi za osnovnu sliku kontejnera (`python:3.12-slim@sha256:…` umesto `python:3.12-slim`) i za tuđe korake CI cevovoda. U martu 2025. napadač je u GitHub akciji `tj-actions/changed-files` preusmerio postojeće oznake verzija na zlonameran commit, koji je u zapise o radu cevovoda ispisivao tajne. Cevovodi koji su akciju koristili po oznaci izvršili su taj kod. Oni koji su je zaključali punim hešom commit-a nisu.
