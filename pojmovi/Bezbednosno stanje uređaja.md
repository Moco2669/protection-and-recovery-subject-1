---
tip: pojam
aliases: [Device security posture, Device posture]
izvor: 'NIST SP 800-207, Zero Trust Architecture, odeljak 2.1: https://csrc.nist.gov/pubs/sp/800/207/final'
status: prihvaćeno
sloj: front
---
# Bezbednosno stanje uređaja (device security posture)

## Definicija

Bezbednosno stanje uređaja je skup podataka koji opisuju trenutno stanje zaštite uređaja. Može da obuhvati verziju i ažuriranost operativnog sistema, stanje zaštitnog softvera i upozorenja o mogućem kompromitovanju. Pri odlučivanju o pristupu sistem koristi te podatke da utvrdi da li uređaj ispunjava uslove iz politike pristupa.

## Primer

U [[Fakturis|Fakturisu]] zaposlena iz finansija traži da preuzme poverljiv izveštaj o uplatama sa [[Poslovni računar|poslovnog laptopa]]. Pretpostavimo da politika zahteva da laptop ima instalirana obavezna bezbednosna ažuriranja i aktivnu zaštitu uređaja. Sistem za upravljanje uređajima beleži rezultate poslednje provere i vreme kada je obavljena.

Prvi put [[Odlučivanje o pristupu i sprovođenje odluke|Policy Engine]] dobija podatak da laptop ispunjava oba uslova i odobrava preuzimanje. Kada zaposlena ponovo zatraži isti izveštaj sa istog laptopa, sistem ima svež podatak da je obavezna zaštita isključena. Policy Engine odbija novi zahtev.

## Kontraprimer

Fakturis ima evidenciju poslovnih laptopova. Kada stigne zahtev, sistem proveri da li je laptop upisan u evidenciju i na osnovu toga ga prihvati. Zapis potvrđuje da je uređaj registrovan u firmi, dok iz njega ne možemo utvrditi da li laptop trenutno ima obavezna ažuriranja ili da li je zaštita aktivna. Isti laptop ostaje registrovan i ako mu se zaštita isključi.

## Napomene

- **Uloga u Zero Trust arhitekturi.** Kada politika u [[Zero Trust arhitektura|Zero Trust arhitekturi]] zahteva da uređaj ispunjava bezbednosne uslove, sistem pri odlučivanju koristi i podatke o njegovom trenutnom stanju. Poslovni laptop može ostati registrovan kod organizacije i nakon što mu se isključi obavezna zaštita. Svež podatak o toj promeni omogućava da [[Odlučivanje o pristupu i sprovođenje odluke|Policy Engine]] ponovo proceni uslov koji se odnosi na uređaj i odbije novi zahtev za pristup poverljivom resursu.
- **Stanje uređaja i procena usklađenosti.** Podatak „zaštita je isključena“ opisuje stanje uređaja. Ishod „uređaj ne ispunjava uslov za pristup“ nastaje kada sistem taj podatak uporedi sa pravilom koje zahteva aktivnu zaštitu. U [[Kontrola pristupa zasnovana na atributima|ABAC-u]] stanje uređaja daje vrednosti koje politika proverava.
- **Svežina podataka.** Poslednja uspešna provera govori kakvo je stanje bilo u trenutku provere. Politika određuje koliko staru procenu prihvata i može da zahteva novu proveru pre odobrenja pristupa.
