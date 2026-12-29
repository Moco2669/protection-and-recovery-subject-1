---
tip: pojam
aliases: [Trust Algorithm]
izvor: 'NIST SP 800-207, Zero Trust Architecture, odeljci 3.3 i 3.3.1: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf#page=28'
status: prihvaćeno
sloj: front
---
# Algoritam za procenu pristupa (Trust Algorithm)

## Definicija

Algoritam za procenu pristupa je postupak kojim [[Odlučivanje o pristupu i sprovođenje odluke|Policy Engine]] procenjuje podatke o zahtevu i primenjuje politiku da bi odlučio o pristupu resursu. U pristupu zasnovanom na kriterijumima proverava da li su svi obavezni uslovi ispunjeni. U pristupu zasnovanom na zbirnoj oceni vrednuje više signala, objedinjuje ih u ocenu i poredi je sa pragom za traženi resurs.

## Primer

Zaposlena iz finansija u [[Fakturis|Fakturisu]] traži da preuzme poverljiv izveštaj o uplatama. U oba pristupa koriste se isti podaci: način potvrde identiteta, stanje zaštite laptopa i vreme poslednje provere uređaja.

| Pristup | Kako Policy Engine donosi odluku |
| --- | --- |
| Prema kriterijumima | Politika zahteva potvrdu identiteta u više koraka, aktivnu zaštitu laptopa i dovoljno skoru proveru uređaja. Ako je provera prestara, zahtev se odbija čak i kada su druga dva uslova ispunjena. |
| Prema zbirnoj oceni | Politika svakom signalu daje određenu težinu. Starija provera spušta ocenu, a potvrda identiteta u više koraka i aktivna zaštita je podižu. Pristup zavisi od toga da li zbirna ocena prelazi prag za poverljivi izveštaj. |

## Kontraprimer

Fakturis izračunava ocenu [[Bezbednosno stanje uređaja|bezbednosnog stanja]] laptopa i prikazuje je administratoru. Ocena služi za monitoring. Aplikacija je ne koristi pri odlučivanju o pristupu izveštaju. Da bi ocena učestvovala u proceni pristupa, Policy Engine bi morao da je uzme u obzir pri primeni politike.

## Napomene

- **Izbor načina procene menja ulogu pojedinačnog signala.** Kod obaveznog kriterijuma, ako uslov nije ispunjen, ostali signali ne mogu da nadoknade taj nedostatak. Kod zbirne ocene mogu da utiču na ukupan ishod. Ako organizacija zahteva da zaštita laptopa uvek bude aktivna, taj uslov može da postavi kao obavezan i da koristi ocenu za preostale signale.
- **Ista procena može da se ponovi tokom sesije.** Ako stigne nov podatak o [[Bezbednosno stanje uređaja|bezbednosnom stanju uređaja]], [[Kontinuirana verifikacija pristupa|kontinuirana verifikacija pristupa]] može da pokrene novu procenu. Algoritam daje ishod, a [[Odlučivanje o pristupu i sprovođenje odluke|PEP]] sprovodi odluku.
