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

Fakturis postavi bezbednosni zahtev „Zaposleni u podršci smeju da vide samo fakture koje su im potrebne za rad.“ Zahtev utvrđuje ograničenje pristupa fakturama. Da bi se primenio pri odlučivanju, potrebno je precizirati pod kojim uslovima se faktura smatra potrebnom za rad zaposlenog.

## Napomene

- [[Kontrola pristupa]] u Fakturisu obuhvata pravilo o čitanju faktura i njegovu primenu.
- **Bezbednosni zahtev** određuje šta pristup resursu mora da zadovolji. U kontraprimeru zahteva da podrška čita samo fakture koje su joj potrebne za rad.
- **Politika kontrole pristupa** je skup pravila koja određuju pod kojim uslovima se pojedine radnje nad resursima dozvoljavaju ili odbijaju. Jedno pravilo te politike u Fakturisu precizira zahtev iz kontraprimera: zaposlenom u podršci dozvoljava se čitanje fakture ako postoji otvoren zahtev za podršku koji mu je dodeljen i odnosi se na tu fakturu. Drugo pravilo može da uređuje ko sme da izmeni fakturu.
- **Model kontrole pristupa** određuje kako se pravilo izražava i na osnovu kojih podataka se proverava. U [[Kontrola pristupa zasnovana na odnosima|ReBAC-u]] pravilo čitanja koristi vezu između zaposlenog i dodeljenog zahteva za podršku, pa vezu između tog zahteva i fakture.
- **Mehanizam kontrole pristupa u primeru** je serverski kod koji pri konkretnom zahtevu proverava te uslove i, prema ishodu provere, vraća PDF ili odbija zahtev.
