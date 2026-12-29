---
tip: pojam
aliases: [Relationship-based access control, ReBAC]
izvor: 'Fong i saradnici, Relationship-Based Access Control Policies and Their Policy Languages: https://pages.cpsc.ucalgary.ca/~pwlfong/Pub/sacmat2011.pdf; Pang i saradnici, Zanzibar: https://www.usenix.org/conference/atc19/presentation/pang'
status: prihvaćeno
sloj: jezgro
---
# Kontrola pristupa zasnovana na odnosima (relationship-based access control, ReBAC)

## Definicija

Kontrola pristupa zasnovana na odnosima je [[Model kontrole pristupa|model kontrole pristupa]] u kojem sistem odlučuje da li je tražena radnja dozvoljena proverom odnosa između subjekta koji traži pristup i resursa. Pravilo može da zahteva neposredan odnos ili niz povezanih odnosa koji vode od subjekta do resursa.

## Primer

U [[Fakturis|Fakturisu]] važi ilustrativno pravilo da zaposleni sme da pregleda fakturu ako je zadužen za otvoreni zahtev za podršku koji se odnosi na tu fakturu.

- **Faktura A.** Jelena je zadužena za otvoreni zahtev 1, a zahtev 1 odnosi se na fakturu A. Sistem proverava obe veze i dozvoljava pregled.
- **Faktura B.** Otvoreni zahtev 2 odnosi se na fakturu B, a za njega je zadužen Jelenin kolega. Sistem ne nalazi niz traženih veza od Jelene do fakture B i odbija pregled.

## Kontraprimer

Fakturis vodi evidenciju o tome kome su zahtevi dodeljeni, dok pri pregledu fakture proverava samo da li korisnik ima ulogu „Korisnička podrška“. Jelena tada može da pregleda obe fakture. Veze postoje u evidenciji, ali odluka o pristupu proizlazi iz prava pristupa dodeljenog ulozi, prema [[Kontrola pristupa zasnovana na ulogama|kontroli pristupa zasnovanoj na ulogama]].

## Napomene

- **Vrsta i smer odnosa utiču na odluku.** Pravilo određuje koje vrste veza moraju da postoje i kojim redosledom se proveravaju. Sama povezanost subjekta i resursa nije dovoljna.
- **ABAC i ReBAC mogu izraziti isto pravilo.** Isto pravilo o fakturama moglo bi se izraziti i u [[Kontrola pristupa zasnovana na atributima|ABAC-u]] poređenjem identiteta zaposlenog sa vrednošću atributa „zaduženi zaposleni“. U ReBAC-u proveravamo niz imenovanih odnosa do fakture. Oba opisa mogu da daju isti ishod.
