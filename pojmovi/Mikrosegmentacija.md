---
tip: pojam
aliases: [Microsegmentation]
izvor: 'NIST SP 800-207, Zero Trust Architecture, odeljak 3.1.2: https://csrc.nist.gov/pubs/sp/800/207/final'
status: prihvaćeno
sloj: front
---
# Mikrosegmentacija (microsegmentation)

## Definicija

Mikrosegmentacija je način ograničavanja mrežne komunikacije kojim se pojedinačni resursi ili male grupe povezanih resursa izdvajaju u logičke segmente. Između segmenata sistem dopušta samo veze koje su predviđene pravilima za rad tih resursa.

## Primer

Pretpostavimo da [[Softverski proizvod|softverski proizvod]] firme [[Fakturis]] ima odvojene servise za korisničku podršku, izveštaje o uplatama i evidenciju uplata. Servisu za izveštaje potrebni su podaci iz evidencije da bi sastavio izveštaj, pa mrežna pravila dopuštaju tu vezu. Servisu za korisničku podršku direktna veza sa evidencijom uplata nije potrebna, pa je blokirana.

Ako je servis za korisničku podršku kompromitovan, mrežna pravila i dalje blokiraju njegovu direktnu vezu sa evidencijom uplata.

## Kontraprimer

Fakturis ima ista tri servisa, raspoređena u odvojene mrežne segmente. Pravila između segmenata dopuštaju sve međusobne veze, pa servis za korisničku podršku može direktno da se poveže sa evidencijom uplata. Sama podela na segmente u ovom slučaju ne ograničava komunikaciju.

## Napomene

- **Opseg primene.** Mrežna pravila mogu da kontrolišu komunikaciju između servisa koji razmenjuju zahteve preko mreže. Pozivi funkcija između modula unutar istog procesa ne prolaze kroz tu mrežnu kontrolu. [NIST SP 800-207A, kontrola pristupa između aplikacija i servisa](https://csrc.nist.gov/pubs/sp/800/207/a/final)
- **Veza sa pretpostavkom kompromitovanja.** U [[Zero Trust arhitektura|Zero Trust arhitekturi]] mikrosegmentacija ograničava do kojih resursa kompromitovani servis može direktno da dođe.
- **Mrežna veza i radnja u aplikaciji.** Pravilo mikrosegmentacije određuje da li jedan servis može da se poveže sa drugim. Servis koji prima zahtev zasebno proverava dozvolu za traženu radnju, prema primenjenom [[Model kontrole pristupa|modelu kontrole pristupa]].
