---
tip: pojam
aliases: [Role-based access control, RBAC]
izvor: 'NIST, Role Based Access Control, referentni model: https://csrc.nist.gov/projects/role-based-access-control/faqs'
status: prihvaćeno
sloj: jezgro
---
# Kontrola pristupa zasnovana na ulogama (role-based access control, RBAC)

## Definicija

Kontrola pristupa zasnovana na ulogama je [[Model kontrole pristupa|model kontrole pristupa]] u kojem se dozvole dodeljuju ulogama, a uloge korisnicima. Uloga objedinjuje dozvole potrebne za određenu funkciju u sistemu. Pri odlučivanju o pristupu sistem proverava da li neka od uloga koje korisnik koristi ima dozvolu za traženu radnju nad resursom.

## Primer

U [[Fakturis|Fakturisu]] uloga „Korisnička podrška“ ima dozvolu za pregled faktura, a uloga „Administracija naloga“ ima dozvolu za otvaranje i deaktiviranje korisničkih naloga. Jeleni je dodeljena samo uloga „Korisnička podrška“ i ona je aktivna u njenoj sesiji. Sistem joj dozvoljava pregled faktura i odbija zahtev za deaktiviranje naloga.

Kada se podršci pridruži novi zaposleni, dobija istu ulogu. Time dobija i dozvolu za pregled faktura, bez pojedinačne dodele te dozvole.

## Kontraprimer

Fakturis pojedinačno upiše da Jelena i njen kolega mogu da pregledaju fakture. Kada u podršku dođe novi zaposleni, administrator mora i njemu direktno da dodeli istu dozvolu. Sva tri korisnika imaju isto pravo, ali ono u ovom primeru potiče iz pojedinačnih dodela, bez uloge koja ga objedinjuje.

## Napomene

- **Dodela uloge i dodela dozvole** su dve različite veze. Prva povezuje korisnika sa ulogom, a druga ulogu sa dozvolom. Tabela uloga i dozvola pokazuje šta pripada kojoj ulozi. Da bismo popunili red za konkretnog korisnika u [[Matrica kontrole pristupa|matrici kontrole pristupa]], potrebno je da znamo i koje uloge korisnik koristi.
- **Hijerarhija uloga** omogućava da jedna uloga nasledi dozvole druge.
- **Eksplozija uloga** može nastati kada se uvodi posebna uloga za svaku kombinaciju odgovornosti i ograničenja pristupa.
