---
tip: pojam
aliases: [Access control model]
izvor: 'NIST SP 800-192, Access Control Model: https://csrc.nist.gov/glossary/term/access_control_model'
status: prihvaćeno
sloj: jezgro
---
# Model kontrole pristupa (access control model)

## Definicija

Model kontrole pristupa je formalni opis pravila [[Kontrola pristupa|kontrole pristupa]] i podataka koje sistem koristi da odredi da li se tražena radnja nad resursom dozvoljava ili odbija.

## Primer

U [[Fakturis|Fakturisu]] Jelena iz korisničke podrške traži da pročita fakturu. U ovom primeru, pristup je dozvoljen kada postoji otvoren zahtev za podršku koji je dodeljen Jeleni i odnosi se na traženu fakturu. Za odluku su zato potrebni podaci o tome kome je zahtev dodeljen, da li je još otvoren i na koju se fakturu odnosi.

Ako Jelena traži fakturu iz svog otvorenog zahteva, čitanje se dozvoljava. Ako traži fakturu iz zahteva koji je dodeljen kolegi, čitanje se odbija.

## Kontraprimer

Fakturis postavi poslovni zahtev „Zaposleni u podršci smeju da vide samo fakture koje su im potrebne za rad.“ To je politika kontrole pristupa. Ona postavlja ograničenje, a ostavlja otvorenim kako će sistem utvrditi da li je Jeleni određena faktura potrebna za rad.

## Napomene

- [[Kontrola pristupa]] u Fakturisu obuhvata pravilo o čitanju faktura i njegovu primenu.
- **Model** opisuje koje uslove treba proveriti da bi Jelena mogla da pročita fakturu. **Mehanizam kontrole pristupa** je serverski kod koji pri konkretnom zahtevu proverava te uslove i, prema ishodu provere, vraća PDF ili odbija zahtev.
