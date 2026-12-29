---
tip: pojam
aliases: [Discretionary access control, DAC]
izvor: 'NIST SP 800-192, Discretionary Access Control: https://csrc.nist.gov/glossary/term/discretionary_access_control'
status: prihvaćeno
sloj: jezgro
---
# Diskreciona kontrola pristupa (discretionary access control, DAC)

## Definicija

Diskreciona kontrola pristupa je [[Model kontrole pristupa|model kontrole pristupa]] u kojem vlasnik resursa ili drugi za to ovlašćeni korisnik može da odluči kome će dodeliti prava pristupa tom resursu.

## Primer

U [[Fakturis|Fakturisu]] Milan je vlasnik poslovnog dokumenta u [[Deljeni mrežni folder|deljenom mrežnom folderu]]. U ovom primeru sistem mu dozvoljava da odabere kome će dati pristup dokumentu. Milan dodeljuje Jeleni pravo da ga čita, jer joj je potreban za obradu korisničkog zahteva. Jelena dobija pravo čitanja, a deljenje dokumenta ostaje među pravima koja ima Milan.

## Kontraprimer

U drugom primeru dokument ima oznaku poverljivosti, a pristup određuje centralno pravilo prema oznaci dokumenta i nivou ovlašćenja zaposlenog. Milan je i dalje vlasnik dokumenta. Ako Jelena nema potreban nivo ovlašćenja, Milanova odluka da joj podeli dokument ne može joj dati pristup.

## Napomene

**Pravo čitanja i pravo daljeg deljenja mogu biti odvojeni.** Milan može Jeleni da dodeli pravo čitanja dokumenta, a da pravo dodele pristupa zadrži za sebe. Ako politika Fakturisa dozvoljava i prenos prava daljeg deljenja, Milan može Jeleni da dodeli i to pravo. Jelena tada može sama da odluči kome će omogućiti čitanje dokumenta.
