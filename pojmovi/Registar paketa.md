---
tip: pojam
aliases: [package registry, package repository, package index]
izvor: 'Python Packaging User Guide, Glossary (Package Index): https://packaging.python.org/en/latest/glossary/; npm Docs, About the public npm registry: https://docs.npmjs.com/about-the-public-npm-registry; PyPI, File name reuse: https://pypi.org/help/#file-name-reuse'
status: predlog
sloj: temelj
---
# Registar paketa (package registry)

## Definicija
Registar paketa je servis koji čuva objavljene pakete [[Softverska zavisnost|softverskih zavisnosti]] pod imenom i brojem verzije, i iz kojeg ih menadžer paketa preuzima po tom imenu i verziji.

## Primer
CI cevovod [[Fakturis|Fakturisa]] izvršava `pip install -r requirements.txt`. Menadžer paketa `pip` za svaki navedeni naziv, na primer `requests`, pita javni registar PyPI koje verzije postoje, bira odgovarajuću i preuzima njen paket. Ilustrativno, firma ima i privatni registar u GitLab-u, u kome je interni paket `fakturis-pdf`, dostupan samo njenim programerima i cevovodu.

Kontraprimer: [[Repozitorijum izvornog koda|repozitorijum izvornog koda]] na GitLab-u nije registar paketa. On čuva izvorni kod sa istorijom izmena. Registar čuva gotove, objavljene pakete, po jedan za svaku verziju, bez istorije razvoja.

## Napomene
- **Menadžer paketa** je alat koji čita spisak potrebnih zavisnosti, razrešava tranzitivne, preuzima pakete iz registra i instalira ih: `pip`, `npm`, Maven. U ovoj bazi nema zasebnu belešku.
- **Javni registri ne proveravaju sadržaj.** Na PyPI i npm svako može da otvori nalog i objavi paket pod imenom koje je slobodno. Registar ne potvrđuje da je kod bezbedan, niti da autor jeste onaj za koga se izdaje. Na tome se zasnivaju [[Napad sličnim imenom paketa]] i [[Napad zabunom zavisnosti]].
- **Ista verzija se ne menja, ali se objavljuje nova.** PyPI ne dozvoljava da se pod istim nazivom datoteke ponovo objavi drugačiji sadržaj, a npm ne dozvoljava ponovnu upotrebu broja verzije. Ko preuzme nalog održavaoca, ipak može da objavi novu verziju sa štetnim kodom ([[Zlonamerni paket]]).
- **Granica poverenja.** Javni registar je van sistema organizacije. Na [[Dijagram toka podataka|dijagramu toka podataka]] crta se kao [[Spoljni entitet|spoljni entitet]], a tok od njega do CI cevovoda prelazi [[Granica poverenja|granicu poverenja]]. Privatni registar je unutar granice, ali sadrži i kopije javnih paketa.
- Javni registar nije [[Spoljni servis|spoljni servis]] u smislu ove baze, jer ga ne poziva proizvod tokom rada, nego alati pri izgradnji.
- Registri slika kontejnera (Docker Hub, GitLab Container Registry) imaju istu ulogu za [[Softverski artefakt|artefakte]] u obliku kontejnerske slike.
