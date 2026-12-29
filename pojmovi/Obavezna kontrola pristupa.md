---
tip: pojam
aliases: [Mandatory access control, MAC]
izvor: 'NIST SP 800-192, Mandatory Access Control: https://csrc.nist.gov/glossary/term/mandatory_access_control'
status: prihvaćeno
sloj: jezgro
---
# Obavezna kontrola pristupa (mandatory access control, MAC)

## Definicija

Obavezna kontrola pristupa je [[Model kontrole pristupa|model kontrole pristupa]] u kojem sistem dozvoljava ili odbija pristup resursu prema pravilima koja utvrđuje centralno ovlašćeno telo. Vlasnik resursa ne može po sopstvenoj odluci da odobri pristup koji ta pravila ne dozvoljavaju.

## Primer

U [[Fakturis|Fakturisu]] Milan pripremi mesečni obračun zarada i sačuva ga u [[Skladište datoteka|skladištu datoteka]]. U ovom primeru mesečne obračune zarada mogu da čitaju samo zaposleni kojima je služba zadužena za obračun odobrila pristup podacima o zaradama.

Jelena radi u korisničkoj podršci i nema to odobrenje. Kada Milan kao vlasnik dokumenta pokuša da joj dodeli pravo čitanja, sistem odbija dodelu.

## Kontraprimer

Ako Milan kao vlasnik istog dokumenta može sam da dodeli Jeleni pravo čitanja, a sistem joj na osnovu te dodele dozvoli pristup, to je primer [[Diskreciona kontrola pristupa|diskrecione kontrole pristupa]].

## Napomene

Organizacija unapred utvrđuje skup pravila za pristup resursima. U ovom primeru pravilo o čitanju važi za sve mesečne obračune zarada, bez obzira na to ko je napravio pojedinačni dokument. Ako se promeni vlasnik dokumenta, sistem nastavlja da primenjuje isto pravilo.
