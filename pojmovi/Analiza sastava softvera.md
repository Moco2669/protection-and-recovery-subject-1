---
tip: pojam
aliases: [SCA, software composition analysis, skeniranje zavisnosti, dependency scanning]
izvor: 'OWASP Dependency-Check: https://owasp.org/www-project-dependency-check/; OWASP Top 10:2021, A06 Vulnerable and Outdated Components: https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/; OSV, Open Source Vulnerabilities: https://osv.dev/; pip-audit: https://pypi.org/project/pip-audit/; NIST SP 800-218, SSDF, PW.4 i RV.1: https://csrc.nist.gov/pubs/sp/800/218/final'
status: predlog
sloj: jezgro
---
# Analiza sastava softvera (SCA, software composition analysis)

## Definicija
Analiza sastava softvera je [[Tehnička kontrola|tehnička]] i [[Detektivna kontrola|detektivna kontrola]] u kojoj alat utvrđuje koje [[Softverska zavisnost|zavisnosti]], u kojim verzijama, proizvod sadrži, upoređuje ih sa bazama javno poznatih ranjivosti i zlonamernih paketa i prijavljuje svaku [[Ranjiva zavisnost|ranjivu zavisnost]] koju nađe.

## Primer
U CI cevovodu [[Fakturis|Fakturisa]] posle instalacije zavisnosti radi alat `pip-audit`. On čita instalirane pakete, šalje upit bazi OSV i prijavljuje, na primer, da verzija biblioteke za čitanje XML-a ima CVE sa ispravkom u novijoj verziji. Ako je nalaz visoke ozbiljnosti, cevovod se zaustavlja i izmena ne može da se spoji dok se zavisnost ne ažurira.

Pored toga, jednom dnevno alat Grype, koji kao ulaz prima i gotov spisak komponenti (`grype sbom:fakturis.cdx.json`), proverava [[Spisak softverskih komponenti|spiskove komponenti]] slika koje već rade na serveru. `pip-audit` za to nije pogodan: proverava Python okruženje i datoteke sa zavisnostima, a spisak komponenti ume da napravi, ali ne i da učita. Kod se nije menjao, ali je mogla biti objavljena nova ranjivost u nekoj od njegovih zavisnosti. Nalaz se šalje Stefanu.

Kontraprimer: alat za statičku analizu koda (SAST) koji u kodu Fakturisa pronađe [[Injekciona ranjivost|injekcionu ranjivost]] ne radi analizu sastava. On ispituje kod koji je organizacija sama napisala, a SCA samo zavisnosti i njihove verzije, ne čitajući njihov kod.

## Napomene
- **Ulazi.** Alat čita datoteke sa spiskom zavisnosti (`requirements.txt`, `package-lock.json`), [[Spisak softverskih komponenti|spisak komponenti]] ili sam [[Softverski artefakt|artefakt]], na primer kontejnersku sliku. Najpotpuniji rezultat daje analiza artefakta, jer vidi i tranzitivne zavisnosti i biblioteke sistema.
- **Baze.** NVD (NIST), OSV, GitHub Advisory Database. Baze se razlikuju po tome kako imenuju pakete, pa isti alat sa različitim bazama može dati različite rezultate.
- **Prijavljuje samo poznato.** Ranjivost koja još nije objavljena i zlonamerni paket koji još niko nije prijavio ne mogu se naći. Zavisnost sa takvom ranjivošću je ipak ranjiva; analiza sastava ne utvrđuje da ranjivosti nema, nego samo da nije pronašla poznatu ([[Ranjiva zavisnost]], Napomene).
- **Lažni nalazi.** Alat prijavljuje ranjivu verziju i kada proizvod ne poziva ranjivu funkciju. Neki alati proveravaju da li je ranjiv kod dostižan iz proizvoda.
- **Preventivna ili detektivna?** Analiza otkriva ranjivost koja već postoji u proizvodu, pa je ovde svrstana u detektivne kontrole. Kada zaustavi cevovod, sprečava da ranjiva verzija stigne na server, i tada deluje kao [[Preventivna kontrola|preventivna]]. Isto pitanje za SAST, DAST i pentest stoji u [[odluke]], Otvorena pitanja.
- Alati za analizu sastava obično proveravaju i licence zavisnosti; to nije bezbednosna, nego pravna provera.
- Primeri alata: `pip-audit`, `npm audit`, OWASP Dependency-Check, Trivy, Grype, Dependabot, GitLab Dependency Scanning. Dependabot i slični alati uz nalaz otvaraju i predlog izmene sa ažuriranom verzijom.
