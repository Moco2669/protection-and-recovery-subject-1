---
tip: pojam
aliases: [software supply chain, lanac isporuke softvera]
izvor: 'NIST SP 800-161r1, Cybersecurity Supply Chain Risk Management Practices for Systems and Organizations: https://csrc.nist.gov/pubs/sp/800/161/r1/final; SLSA v1.0, Terminology: https://slsa.dev/spec/v1.0/terminology; NIST SP 800-218, Secure Software Development Framework (SSDF): https://csrc.nist.gov/pubs/sp/800/218/final'
status: predlog
sloj: temelj
---
# Lanac snabdevanja softvera (software supply chain)

## Definicija
Lanac snabdevanja softvera je skup svih koraka, alata, ljudi i tuđih komponenti kroz koje [[Softverski proizvod|softverski proizvod]] prolazi od izvornog koda do verzije koja se izvršava na [[Server|serveru]]: pisanje i čuvanje koda, preuzimanje [[Softverska zavisnost|zavisnosti]], izgradnja [[Softverski artefakt|artefakta]], njegovo čuvanje i postavljanje.

## Primer
Lanac snabdevanja proizvoda firme [[Fakturis]], u ilustrativnoj postavci:

1. Milan upisuje izmenu u [[Repozitorijum izvornog koda|repozitorijum]] na internom GitLab-u.
2. CI cevovod na GitLab-u preuzima kod i, iz javnog [[Registar paketa|registra paketa]] PyPI, Python biblioteke koje proizvod koristi.
3. Cevovod pokreće testove i gradi kontejnersku sliku, [[Softverski artefakt|softverski artefakt]] sa kodom i zavisnostima.
4. Slika se čuva u registru slika na GitLab-u.
5. Aplikacioni server preuzima sliku i pokreće je kao [[Kontejner|kontejner]].

Svaki od ovih koraka je karika lanca. Kod koji se izvršava na serveru zavisi od svih njih, a ne samo od Milanove izmene.

Kontraprimer: [[Spoljni servis|spoljni servis]] za naplatu nije deo lanca snabdevanja softvera. Proizvod ga poziva tokom rada, ali njegov kod ne ulazi u artefakt Fakturisa. Biblioteka kojom proizvod šalje zahteve tom servisu jeste deo lanca.

## Napomene
- **Karike van organizacije.** Veliki deo lanca ne kontroliše organizacija: autori biblioteka, javni registar, ponekad i sam CI servis. Na [[Dijagram toka podataka|dijagramu toka podataka]] tokovi od tih karika prelaze [[Granica poverenja|granicu poverenja]].
- **Alati su takođe karike.** Kompajler, menadžer paketa, CI runner i dodaci razvojnog okruženja izvršavaju se sa pravom da menjaju ono što se gradi. Kompromitovan alat menja proizvod iako je kod ispravan.
- **Lanac i proizvod.** Pojam opisuje put do proizvoda, ne sam proizvod. Isti proizvod u dve firme može imati različite lance, na primer ako jedna gradi na svom serveru, a druga u oblaku.
- CI cevovod je u ovoj bazi pretpostavljen pojam ([[odluke]]).
- Napadi koji koriste neku kariku lanca opisani su u belešci [[Napad na lanac snabdevanja softvera]]. Kontrole po karikama: [[Zaključavanje verzija zavisnosti]] (zavisnosti), [[Potpisivanje artefakata]] (artefakt), [[Spisak softverskih komponenti]] i [[Analiza sastava softvera]] (pregled sastava), a način rada koji ih povezuje je [[DevSecOps]].
- **Ideja za vizualizaciju:** lanac kao niz kutija levo-desno (programer → repozitorijum → CI ← registar paketa → artefakt → server), sa granicom poverenja oko karika koje firma kontroliše.
