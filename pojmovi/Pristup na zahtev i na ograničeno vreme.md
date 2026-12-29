---
tip: pojam
aliases: [Just-in-Time Access, JIT Access]
izvor: 'Microsoft Learn, Secure data with Zero Trust: https://learn.microsoft.com/security/zero-trust/data'
status: prihvaćeno
sloj: front
---
# Pristup na zahtev i na ograničeno vreme (Just-in-Time Access, JIT)

## Definicija

Pristup na zahtev i na ograničeno vreme je način dodele prava pri kojem se korisniku pravo aktivira kada mu je potrebno za određeni zadatak i automatski ukida po isteku odobrenog perioda.

## Primer

U [[Fakturis|Fakturisu]] zaposlena iz finansija treba da pregleda arhivirani izveštaj o uplatama zbog jednokratne provere. Redovna uloga joj omogućava rad sa tekućim izveštajima, a za arhivirani izveštaj traži posebno pravo čitanja. Nakon odobrenja sistem joj aktivira to pravo na jedan sat.

Po isteku sata sistem ukida pravo čitanja arhiviranog izveštaja. Ako zaposlena ponovo zatraži pristup, potrebno je novo odobrenje. Njena redovna prava za rad sa tekućim izveštajima i dalje važe.

## Kontraprimer

Fakturis zaposlenoj trajno dodeli pravo čitanja arhiviranih izveštaja, a aplikacija zatvara njenu sesiju nakon jednog sata. Kad se ponovo prijavi, ona može odmah da otvori isti arhivirani izveštaj. Istekla je sesija, dok je pravo pristupa ostalo dodeljeno.

## Napomene

- **Obim i trajanje pristupa.** Princip najmanjih privilegija u [[Zero Trust arhitektura|Zero Trust arhitekturi]] ograničava pristup na prava potrebna za konkretan zadatak. JIT određuje kada se pravo aktivira i koliko dugo važi. U administraciji se sa JIT-om može kombinovati *Just Enough Administration* (JEA), koji ograničava koje radnje korisnik može da izvrši. Na primer, Milan dobije pristup na 30 minuta, a u toj sesiji može samo da ponovo pokrene određeni servis Fakturisa. [Microsoft Learn, Just Enough Administration](https://learn.microsoft.com/powershell/scripting/security/remoting/jea/overview)
- **Pristup može prestati i pre isteka.** Ako se tokom odobrenog sata pojavi signal da uređaj više ne ispunjava uslove, [[Kontinuirana verifikacija pristupa|kontinuirana verifikacija pristupa]] može da dovede do ranijeg prekida. Istek JIT odobrenja važi i kada se okolnosti ne promene.
