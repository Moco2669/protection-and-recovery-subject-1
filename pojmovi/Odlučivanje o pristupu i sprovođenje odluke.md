---
tip: pojam
aliases: [Policy Decision Point, PDP, Policy Enforcement Point, PEP, Policy Engine, Policy Administrator]
izvor: 'NIST SP 800-207, Zero Trust Architecture, odeljak 3: https://csrc.nist.gov/pubs/sp/800/207/final'
status: prihvaćeno
sloj: front
---
# Odlučivanje o pristupu i sprovođenje odluke (PDP/PEP)

## Definicija

Odlučivanje o pristupu i sprovođenje odluke obuhvataju procenu zahteva prema politici pristupa i primenu dobijene odluke na pristup resursu. **Tačka odlučivanja o pristupu** (Policy Decision Point, PDP) obuhvata dve funkcije. **Policy Engine** procenjuje zahtev i donosi odluku o odobrenju, odbijanju ili opozivu pristupa. **Policy Administrator** na osnovu te odluke izdaje nalog za uspostavljanje, blokiranje ili prekid pristupa. **Tačka sprovođenja odluke** (Policy Enforcement Point, PEP) kontroliše pristup resursu i izvršava taj nalog.

## Primer

U [[Fakturis|Fakturisu]] zaposlena iz finansija traži da otvori poverljiv izveštaj o uplatama. Zahtev prolazi kroz pristupni prolaz koji ima ulogu PEP-a u primeru [[Zero Trust arhitektura|Zero Trust arhitekture]].

1. Policy Engine proverava njeno odeljenje, oznaku izveštaja i stanje laptopa prema pravilu iz beleške [[Kontrola pristupa zasnovana na atributima]] i odobrava pristup.
2. Policy Administrator nalaže pristupnom prolazu da omogući sesiju do izveštaja.
3. PEP omogućava pristup izveštaju. Ako tokom rada stigne upozorenje o laptopu i Policy Engine opozove odluku, Policy Administrator šalje nalog za prekid, a PEP zatvara sesiju.

## Kontraprimer

Fakturis ima [[Sistem za zapise o radu]] koji prikuplja upozorenja sa službenih laptopova. Dok zaposlena iz finansija ima otvoren poverljiv izveštaj, zaštitni softver prijavi da je njen laptop potencijalno kompromitovan. Sistem za zapise prikaže upozorenje administratoru, ali je sesija i dalje aktivna i aplikacija dopušta preuzimanje izveštaja.

Upozorenje je vidljivo administratoru. Sistem ne koristi taj signal da ponovo proceni pristup aktivnoj sesiji, pa zaposlena i dalje može da preuzme izveštaj.

## Napomene

- **Zašto razdvajamo odlučivanje i sprovođenje.** Policy Engine može da primenjuje istu politiku za više PEP-ova. Ako pregled izveštaja i preuzimanje PDF-a imaju odvojene pristupne tačke, svaka može da koristi isti PDP i da sprovede odluku za radnju koju kontroliše. Tako se pravilo o stanju uređaja može promeniti u politici koju koristi PDP, dok svaka pristupna tačka sprovodi dobijenu odluku.
- **Kako odluka stiže do resursa.** Policy Engine utvrđuje ishod procene. Policy Administrator tu odluku povezuje sa konkretnim zahtevom ili sesijom i šalje odgovarajući nalog PEP-u. PEP je na putu do resursa i može da omogući pristup, blokira zahtev ili zatvori postojeću sesiju. Te logičke funkcije mogu da rade u istoj aplikaciji ili u više komponenti.
- **Opoziv pristupa tokom sesije.** Kada Policy Engine opozove prethodno odobrenje, Policy Administrator šalje nalog za prekid, a PEP ga primenjuje na već otvorenu sesiju. Od tog trenutka korisnik gubi pristup resursu kroz tu sesiju.
