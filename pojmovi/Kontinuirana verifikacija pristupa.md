---
tip: pojam
aliases: [Continuous verification]
izvor: 'NIST SP 800-207, Zero Trust Architecture, odeljci 2.1 i 3: https://csrc.nist.gov/pubs/sp/800/207/final'
status: prihvaćeno
sloj: front
---
# Kontinuirana verifikacija pristupa (continuous verification)

## Definicija

Kontinuirana verifikacija pristupa je postupak u kojem sistem tokom aktivne sesije ponovo procenjuje da li su i dalje ispunjeni uslovi pod kojima je pristup odobren. Procena se može pokrenuti kada stigne novi bezbednosni signal ili u intervalima koje određuje politika. Na osnovu rezultata sistem odlučuje da li će pristup ostati dozvoljen, biti ograničen ili opozvan.

## Primer

U [[Fakturis|Fakturisu]] zaposlena iz finansija otvara poverljiv izveštaj o uplatama sa poslovnog laptopa koji ispunjava bezbednosne zahteve. Dok je sesija aktivna, zaštitni softver prijavljuje da je obavezna zaštita na laptopu isključena. To menja podatak o [[Bezbednosno stanje uređaja|bezbednosnom stanju uređaja]] na osnovu kojeg je pristup odobren.

Politika nalaže ponovnu procenu kada stigne takvo upozorenje. [[Odlučivanje o pristupu i sprovođenje odluke|Policy Engine]] utvrđuje da laptop više ne ispunjava uslov i opoziva pristup. Policy Administrator šalje nalog za prekid, a PEP zatvara sesiju. Zaposlena više ne može da preuzme izveštaj kroz tu sesiju.

## Kontraprimer

Fakturis proverava stanje laptopa kada zaposlena otvori izveštaj. Tokom sesije [[Sistem za zapise o radu|sistem za zapise o radu]] zabeleži da je zaštita isključena, ali upozorenje ne pokreće ponovnu procenu. Zaposlena i dalje može da preuzme izveštaj sve dok sesija ne istekne. Pri sledećem otvaranju izveštaja stanje laptopa biće ponovo provereno, dok se odluka za prethodnu sesiju nije promenila.

## Napomene

- **Monitoring daje podatke za procenu.** Upozorenje o uređaju je signal da se stanje promenilo. Politika određuje da li taj signal pokreće ponovnu procenu i pod kojim uslovima se pristup zadržava ili opoziva.
- **„Kontinuirana“ opisuje proveru tokom trajanja pristupa.** Korisnik može da nastavi rad bez ponovnog unošenja lozinke dok sistem u pozadini procenjuje relevantne signale. Ako novi podaci zahtevaju dodatnu potvrdu identiteta, politika može da zatraži i tu proveru. U [[Zero Trust arhitektura|Zero Trust arhitekturi]] početna odluka može da se preispita dok pristup još traje.
