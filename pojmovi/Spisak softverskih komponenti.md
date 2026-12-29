---
tip: pojam
aliases: [SBOM, software bill of materials, softverska sastavnica]
izvor: 'NTIA, The Minimum Elements For a Software Bill of Materials (SBOM) (2021): https://www.ntia.gov/report/2021/minimum-elements-software-bill-materials-sbom; CISA, SBOM: https://www.cisa.gov/sbom; CycloneDX Specification: https://cyclonedx.org/specification/overview/; SPDX Specification: https://spdx.dev/'
status: predlog
sloj: jezgro
---
# Spisak softverskih komponenti (SBOM, software bill of materials)

## Definicija
Spisak softverskih komponenti je mašinski čitljiv dokument koji za jedan [[Softverski artefakt|softverski artefakt]] navodi sve komponente od kojih je sastavljen, direktne i tranzitivne [[Softverska zavisnost|zavisnosti]], sa nazivom, verzijom, dobavljačem i jedinstvenim identifikatorom svake, i odnosima među njima.

## Primer
CI cevovod [[Fakturis|Fakturisa]] posle izgradnje kontejnerske slike `fakturis:2026.12.1` alatom pravi spisak u formatu CycloneDX (JSON) i čuva ga uz sliku. Spisak sadrži Python pakete proizvoda, ali i biblioteke operativnog sistema iz slike, svaki sa identifikatorom kao što je `pkg:pypi/requests@2.32.3`.

Kada se objavi nova kritična ranjivost, Stefan ne mora da pita programere šta koriste. Pretraži spiskove svih slika koje rade na serverima i za nekoliko minuta zna da li je i gde pogođena verzija. Tako je bilo u decembru 2021. sa Log4Shell-om: organizacije sa spiskovima znale su odmah gde je Log4j, ostale su ga danima tražile.

Kontraprimer: `requirements.txt` nije spisak softverskih komponenti. Obično navodi samo direktne zavisnosti, često bez tačnih verzija, i opisuje šta treba preuzeti, a ne šta se zaista nalazi u artefaktu. Biblioteke operativnog sistema u slici u njemu nisu.

## Napomene
- **Sam po sebi nije zaštita.** Spisak je podatak, ne mehanizam. On omogućava [[Detektivna kontrola|detektivnu kontrolu]], [[Analiza sastava softvera|analizu sastava]], i ubrzava [[Korektivna kontrola|korektivnu]]: ažuriranje svih pogođenih proizvoda. Pravljenje spiska pri svakoj izgradnji je [[Tehnička kontrola|tehnička]], a pravilo da ga ima svaki artefakt [[Organizaciona kontrola|organizaciona kontrola]].
- **Minimalni elementi** prema NTIA (2021): naziv dobavljača, naziv komponente, verzija, drugi jedinstveni identifikatori, odnos zavisnosti, autor podataka o spisku i vreme izrade.
- **Formati.** SPDX (Linux Foundation, ISO/IEC 5962) i CycloneDX (OWASP). Identifikator paketa najčešće je purl (package URL).
- **Poređenje.** Engleski naziv dolazi iz proizvodnje: *bill of materials* je spisak delova od kojih je proizvod sastavljen, kao deklaracija sastojaka na pakovanju hrane.
- **Spisak opisuje jedan artefakt.** Nova izgradnja daje nov spisak. Ako se spisak pravi iz repozitorijuma, a ne iz artefakta, ne vidi ono što je u izgradnji dodato, uključujući izmene iz [[Kompromitovanje izgradnje|kompromitovanja izgradnje]].
- Spisak se može i potpisati, zajedno sa artefaktom ([[Potpisivanje artefakata]]).
- **Granica.** Spisak kaže šta je u artefaktu, a ne da li je to bezbedno. [[Zlonamerni paket]] se u spisku vidi kao svaki drugi paket.
