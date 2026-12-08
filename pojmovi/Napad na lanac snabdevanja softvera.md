---
tip: pojam
aliases: [supply chain attack, software supply chain attack, napad preko dobavljača]
izvor: 'definicija napada sa predavanja ZOSS 03; ENISA, Threat Landscape for Supply Chain Attacks (2021): https://www.enisa.europa.eu/publications/threat-landscape-for-supply-chain-attacks; MITRE ATT&CK T1195, Supply Chain Compromise: https://attack.mitre.org/techniques/T1195/; CISA, Defending Against Software Supply Chain Attacks (2021): https://www.cisa.gov/resources-tools/resources/defending-against-software-supply-chain-attacks'
status: predlog
sloj: jezgro
---
# Napad na lanac snabdevanja softvera (software supply chain attack)

## Definicija
Napad na lanac snabdevanja softvera je napad u kome napadač ne napada ciljni [[Softverski proizvod|softverski proizvod]] neposredno, nego najpre kompromituje neku kariku njegovog [[Lanac snabdevanja softvera|lanca snabdevanja]], tako da štetan kod stigne u proizvod ili do njegovih korisnika kroz uobičajen put isporuke.

## Primer
SolarWinds (2020). Napadači su upali u sistem za izgradnju firme SolarWinds i postavili program koji je, tokom svake izgradnje proizvoda Orion, podmetao izmenjenu izvornu datoteku sa zadnjim vratima. Repozitorijum je ostao neizmenjen. Gotov paket je potpisan sertifikatom firme i objavljen kao redovno ažuriranje, a prema podacima SolarWinds-a preuzelo ga je do 18.000 korisnika. Napadači su zatim kod izabranih korisnika, među njima i američkih državnih institucija, nastavili napad. Ovo je [[Kompromitovanje izgradnje|kompromitovanje izgradnje]].

Kontraprimer: napadač koji šalje pripremljen zahtev preko forme za fakture u [[Fakturis|Fakturisu]] izvodi [[Injekcioni napad|injekcioni napad]], a ne napad na lanac snabdevanja. On napada proizvod neposredno, preko njegovog ulaza.

## Napomene
- **Dva napada u jednom.** ENISA ovakav napad opisuje kao spoj najmanje dva napada: jednog na dobavljača i drugog, preko dobavljača, na krajnji cilj. Prema definiciji napada sa predavanja, prvi deo niza radnji je sticanje mogućnosti koju napadač nema: da njegov kod uđe u proizvod.
- **Vrste napada u ovoj bazi**, prema karici preko koje napadač ubacuje kod:
  - zavisnost iz registra paketa: [[Napad sličnim imenom paketa]] i [[Napad zabunom zavisnosti]]; preuzimanje postojećeg paketa (ukradenim nalogom održavaoca ili predajom održavanja, kao kod event-stream-a) nema zasebnu belešku
  - sistem za izgradnju: [[Kompromitovanje izgradnje]]
- **Sredstvo napada nije vrsta napada.** [[Zlonamerni paket]] je sredstvo kojim se izvode napadi preko zavisnosti, kao što je [[Eksploit]] sredstvo za iskorišćavanje ranjivosti. Napad je ceo niz radnji kojim napadač postigne da se paket objavi i instalira.
- **Ranjiva zavisnost nije napad na lanac.** Kada napadač iskoristi poznatu grešku u biblioteci koju proizvod koristi, on napada proizvod neposredno, a dobavljač nije kompromitovan. To je [[Ranjiva zavisnost|ranjiva zavisnost]] i napad iskorišćavanjem ranjivosti. Neki izvori i to svrstavaju u rizike lanca snabdevanja, ali ne i u napade na njega.
- **Tipovi pretnji.** Ubacivanje koda u tuđi paket ili artefakt je [[Narušavanje integriteta podataka|narušavanje integriteta]] koda. Paket koji se izdaje za drugi je [[Lažno predstavljanje|lažno predstavljanje]]. Krajnji ishod zavisi od ubačenog koda: najčešće krađa tajni ([[Narušavanje poverljivosti podataka]]) ili zadnja vrata.
- **Domet.** Jedna kompromitovana karika pogađa sve koji je koriste. Zato su popularne biblioteke i alati privlačna meta.
- MITRE ATT&CK ovu tehniku vodi kao T1195, sa podtehnikama za zavisnosti i razvojne alate (T1195.001) i za sam softver (T1195.002).

## Zaštita
- Zavisnosti se uzimaju u tačno zapisanoj verziji i sadržaju: [[Zaključavanje verzija zavisnosti]].
- Server pokreće samo artefakt koji je potpisala organizacija: [[Potpisivanje artefakata]].
- Organizacija zna od čega je proizvod sastavljen i proverava sastav: [[Spisak softverskih komponenti]] i [[Analiza sastava softvera]].
- Sistem za izgradnju štiti se kao [[Server|server]] sa najosetljivijim podacima, jer ima pravo da menja ono što se isporučuje.
- Provere se izvode automatski pri svakoj izmeni: [[DevSecOps]].
