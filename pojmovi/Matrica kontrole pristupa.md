---
tip: pojam
aliases: [Access control matrix]
izvor: 'Butler W. Lampson, Protection: https://science.slc.edu/jmarshall/courses/2005/fall/cs190/Spapers/6-LampsonProtection.pdf'
status: prihvaćeno
sloj: jezgro
---
# Matrica kontrole pristupa (access control matrix)

## Definicija

Matrica kontrole pristupa je prikaz prava pristupa u kojem redovi predstavljaju subjekte koji mogu da pristupaju resursima, kolone predstavljaju resurse, a svaka ćelija sadrži prava subjekta nad odgovarajućim resursom.

## Primer

U [[Fakturis|Fakturisu]] Jelena obrađuje otvoren zahtev za podršku koji se odnosi na fakturu A, dok njen kolega obrađuje otvoren zahtev za fakturu B. Prema pravilu iz beleške [[Model kontrole pristupa]], svako ima pravo čitanja fakture iz svog zahteva.

| Subjekt | Faktura A | Faktura B |
| --- | --- | --- |
| Jelena | Čitanje | ∅ |
| Kolega iz podrške | ∅ | Čitanje |

Znak ∅ označava da subjekt nema nijedno pravo nad tom fakturom u prikazanom primeru. Ako se zahtev za fakturu A dodeli kolegi, menja se i prikaz prava u koloni za tu fakturu.

## Kontraprimer

Spisak „Zahtev za fakturu A dodeljen je Jeleni, a zahtev za fakturu B njenom kolegi“ prikazuje raspodelu posla. Da bismo popunili matricu, potrebno je i pravilo koje kaže koja prava proizlaze iz te dodele.

## Napomene

- Matrica pokazuje koja prava postoje u datom stanju sistema. Beleška [[Model kontrole pristupa]] objašnjava kako se do tih prava dolazi.
- Subjekt može biti i program. Na primer, [[Softverski proizvod|softverski proizvod]] Fakturisa pristupa [[Baza podataka|bazi podataka]] preko [[Servisni nalog|servisnog naloga]], pa matrica može da prikaže prava tog naloga nad tabelama.
- U ovom primeru red „Jelena“ prikazuje prava konkretnog subjekta. U tabeli uloga i resursa, pomenutoj u belešci [[Kontrola pristupa]], red „Korisnička podrška“ prikazuje prava pristupa dodeljena ulozi. Da iz te tabele utvrdimo Jelenina prava, treba nam i podatak o tome koje su joj uloge dodeljene.
- **Lista kontrole pristupa** (access control list, ACL) navodi ko ima koja prava nad jednim resursom. U klasičnoj matrici odgovara jednoj koloni. Na primer, ACL za fakturu A navodi da Jelena ima pravo čitanja.
