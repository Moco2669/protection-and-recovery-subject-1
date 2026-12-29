---
tip: pojam
aliases: [build compromise, compromised build, kompromitovan sistem za izgradnju, build system compromise]
izvor: 'SLSA v1.0, Threats & mitigations (E: Compromise build process): https://slsa.dev/spec/v1.0/threats; CrowdStrike, SUNSPOT: An Implant in the Build Process (2021): https://www.crowdstrike.com/blog/sunspot-malware-technical-analysis/; CISA, Defending Against Software Supply Chain Attacks (2021): https://www.cisa.gov/resources-tools/resources/defending-against-software-supply-chain-attacks'
status: predlog
sloj: jezgro
---
# Kompromitovanje izgradnje (build compromise)

## Definicija
Kompromitovanje izgradnje je [[Napad na lanac snabdevanja softvera|napad na lanac snabdevanja]] u kome napadač stekne kontrolu nad sistemom ili koracima izgradnje i izmeni [[Softverski artefakt|softverski artefakt]] tako da sadrži kod koji ne potiče iz pregledanog izvornog koda, dok [[Repozitorijum izvornog koda|repozitorijum]] ostaje neizmenjen.

## Primer
SolarWinds (2020). Na serveru za izgradnju proizvoda Orion napadači su postavili program SUNSPOT. On je pratio pokretanje kompajlera i, tokom izgradnje, jednu izvornu datoteku zamenjivao verzijom sa zadnjim vratima, a posle izgradnje vraćao original. Programeri u repozitorijumu nisu imali šta da primete. Artefakt je potpisan važećim sertifikatom firme, jer je potpisivanje bilo poslednji korak iste izgradnje.

Ilustrativno za [[Fakturis]]: CI runner GitLab-a radi na zajedničkom [[Server|serveru]] koji Stefan koristi i za druge poslove. Napadač koji preko druge usluge na tom serveru dobije pravo upisa u direktorijum runnera može da izmeni datoteke posle preuzimanja koda, a pre pravljenja kontejnerske slike. Slika u registru tada ne odgovara kodu u GitLab-u.

Kontraprimer: napadač koji ukradenim tokenom upiše štetan kod u repozitorijum ne kompromituje izgradnju. Izmena je vidljiva u istoriji, sa imenom autora, a izgradnja je ispravno izgradila ono što je u repozitorijumu.

## Napomene
- **Zašto je opasno.** Pregled koda proverava repozitorijum, a na serveru radi artefakt ([[Softverski artefakt]]). Sistem za izgradnju je jedino mesto koje pretvara jedno u drugo i ima pravo da potpiše rezultat.
- **Potpis ne pomaže ako je potpisivanje deo iste izgradnje.** [[Digitalni potpis]] potvrđuje da artefakt nije menjan *posle* potpisivanja. Kod SolarWinds-a izmena je nastala *pre* potpisa, pa je potpis bio ispravan. Videti [[Potpisivanje artefakata]].
- **Šta napadač može da menja:** izvorne datoteke tokom izgradnje, alate (kompajler, dodatke), zavisnosti preuzete u izgradnji, ili gotov artefakt pre nego što se sačuva.
- **Srodan slučaj, XZ Utils (2024).** Zadnja vrata u biblioteci za kompresiju bila su skrivena u test datotekama u repozitorijumu, a skripta koja ih je aktivirala pri izgradnji postojala je samo u objavljenoj arhivi izvornog koda, ne i u repozitorijumu. Ubacio ih je sam održavalac, pa je to i [[Zlonamerni paket|zlonamerni paket]], ali pokazuje isto: ono što se gradi nije isto što se pregleda.
- Ovo je [[Narušavanje integriteta podataka|narušavanje integriteta]] koda. Sistem za izgradnju ima i tajne (ključ za potpis, tokene za registar), pa je često praćeno i [[Narušavanje poverljivosti podataka|narušavanjem poverljivosti]].

## Zaštita
- Izgradnja se izvršava u izdvojenom okruženju koje se pravi za svaku izgradnju i posle briše, na primer u novom [[Kontejner|kontejneru]] ili [[Virtuelna mašina|virtuelnoj mašini]], a ne na zajedničkom serveru.
- Sistem za izgradnju izdaje potpisanu izjavu o poreklu artefakta (provenance): iz kog commit-a, kojim koracima i sa kojim zavisnostima je nastao. SLSA nivoi izgradnje opisuju koliko je ta izjava pouzdana.
- Ponovljiva izgradnja (reproducible build): ako dve nezavisne izgradnje istog koda daju bit-po-bit isti artefakt, izmena na jednoj se otkriva poređenjem [[Kriptografska heš funkcija|heševa]].
- Ključ za potpis čuva se u [[Skladište tajni|skladištu tajni]] ili hardverskom modulu, i dostupan je samo koraku potpisivanja.
- Pravo upisa na sistem za izgradnju imaju samo [[Servisni nalog|servisni nalozi]] cevovoda i administrator.
