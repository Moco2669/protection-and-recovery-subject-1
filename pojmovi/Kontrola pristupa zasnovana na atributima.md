---
tip: pojam
aliases: [Attribute-based access control, ABAC]
izvor: 'NIST SP 800-162, Guide to Attribute Based Access Control (ABAC) Definition and Considerations: https://csrc.nist.gov/pubs/sp/800/162/upd2/final'
status: prihvaćeno
sloj: jezgro
---
# Kontrola pristupa zasnovana na atributima (attribute-based access control, ABAC)

## Definicija

Kontrola pristupa zasnovana na atributima je [[Model kontrole pristupa|model kontrole pristupa]] u kojem sistem odlučuje da li je tražena radnja dozvoljena tako što proverava da li vrednosti relevantnih atributa ispunjavaju uslove iz pravila pristupa. Atributi mogu opisivati korisnika ili program koji traži pristup, resurs, traženu radnju ili okolnosti zahteva.

## Primer

Pretpostavimo da u [[Fakturis|Fakturisu]] važi sledeće pravilo. Zaposleni iz finansija može da preuzme poverljiv izveštaj o uplatama samo sa uređaja čija je usklađenost sa bezbednosnim zahtevima firme potvrđena. Pri zahtevu za preuzimanje aplikacija proverava odeljenje zaposlenog, oznaku izveštaja i bezbednosno stanje uređaja.

Zaposlena iz finansija preuzima izveštaj sa [[Poslovni računar|poslovnog laptopa]] koji ispunjava zahteve. Kada ista zaposlena zatraži isti izveštaj sa privatnog računara čija usklađenost nije potvrđena, sistem odbija zahtev.

## Kontraprimer

U drugom primeru Fakturis dozvolu za preuzimanje izveštaja o uplatama dodeljuje ulozi „Finansije“. Zaposlena dobija pristup preko te uloge, pa sistem dozvoljava preuzimanje sa oba računara. To je primer [[Kontrola pristupa zasnovana na ulogama|kontrole pristupa zasnovane na ulogama]].

## Napomene

- **Atribut** je osobina koja ima konkretnu vrednost. U primeru su „odeljenje = finansije“, „oznaka izveštaja = poverljivo“ i „stanje uređaja = usklađen“ vrednosti koje sistem proverava.
- **Atributi mogu da se menjaju.** Ako se promeni vrednost atributa koji pravilo koristi, može da se promeni i odluka o pristupu. U ABAC-u je zato važno da sistem koristi pouzdan i dovoljno ažuran izvor vrednosti atributa.
- **Uloga može da bude jedan od atributa.** Pravilo može da zahteva određenu ulogu i da uz nju proveri svojstva resursa ili okolnosti zahteva.
