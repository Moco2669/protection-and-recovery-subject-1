---
tip: pojam
aliases: [vulnerable dependency, vulnerable component, ranjiva komponenta]
izvor: 'MITRE CWE-1395, Dependency on Vulnerable Third-Party Component: https://cwe.mitre.org/data/definitions/1395.html; OWASP Top 10:2021, A06 Vulnerable and Outdated Components: https://owasp.org/Top10/A06_2021-Vulnerable_and_Outdated_Components/; CVE Program, About: https://www.cve.org/About/Overview; US GAO-18-559, Data Protection: Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach: https://www.gao.gov/products/gao-18-559'
status: predlog
sloj: jezgro
---
# Ranjiva zavisnost (vulnerable dependency)

## Definicija
Ranjiva zavisnost je [[Softverska zavisnost|softverska zavisnost]] u verziji koja sadrži ranjivost, a koju [[Softverski proizvod|softverski proizvod]] koristi.

## Primer
Equifax (2017). U martu 2017. objavljena je ranjivost u veb okviru Apache Struts (CVE-2017-5638), zajedno sa ispravljenom verzijom. Equifax-ov portal za pritužbe građana i dalje je koristio ranjivu verziju. Od maja su napadači preko nje izvršavali komande na serveru i mesecima čitali podatke; pogođeno je oko 147 miliona ljudi. Ranjivost je bila u tuđem kodu, ali je ranjiv bio Equifax-ov proizvod, jer ga je ugradio i nije ažurirao.

Kontraprimer: ranjivost u samom PostgreSQL serveru koji koristi [[Fakturis]] nije ranjiva zavisnost. [[Baza podataka]] je zasebna komponenta sistema sa kojom proizvod razmenjuje podatke preko mreže, pa je to ranjivost te komponente. Ranjivost u drajveru `psycopg`, koji se izvršava u procesu proizvoda, jeste ranjiva zavisnost ([[Softverska zavisnost]], kontraprimer).

## Napomene
- **Ranjivost se nasleđuje.** Prema definiciji sa predavanja, ranjivost je osobina komponente. Ugradnjom biblioteke ranjivost biblioteke postaje osobina proizvoda, jer se njen kod izvršava u procesu proizvoda ([[Softverska zavisnost]]).
- **Vrsta greške je obična.** Ranjivost u zavisnosti može biti bilo koje vrste iz ove baze. Log4Shell (CVE-2021-44228, 2021) u Java biblioteci Log4j bio je vrsta [[Injekciona ranjivost|injekcione ranjivosti]]: tekst upisan u zapis o radu tumačen je kao izraz koji učitava kod sa udaljenog servera. CVE-2023-4863 u biblioteci libwebp bio je [[Prekoračenje bafera|prekoračenje bafera]] na [[Heap|heap-u]], koje je pogodilo pregledače i mnoge aplikacije koje ugrađuju tu biblioteku.
- **Postojanje i otkrivanje.** Prema definiciji sa predavanja, ranjivost postoji i kada niko za nju ne zna. Zato i zavisnost sa ranjivošću koju još niko nije otkrio ili objavio jeste ranjiva zavisnost. Javno poznavanje nije uslov postojanja, nego uslov otkrivanja: [[Analiza sastava softvera]] može da prijavi samo ranjivost koja je već objavljena, a za neotkrivenu organizacija ne može da zna.
- **CVE.** Javno poznata ranjivost obično ima CVE identifikator (Common Vulnerabilities and Exposures), npr. CVE-2017-5638. Baze poput NVD i OSV povezuju identifikator sa paketima i verzijama na koje se odnosi; na tome radi [[Analiza sastava softvera]]. Ozbiljnost se često izražava CVSS ocenom; Rizik u bazi još nije definisan ([[odluke]], Otvorena pitanja).
- **Ranjiva nije uvek iskoristiva.** Ako proizvod nikada ne poziva ranjivu funkciju biblioteke, napadač možda ne može da iskoristi grešku. Zavisnost je i dalje ranjiva po definiciji, a procena iskoristivosti je odvojen posao.
- **Nije napad na lanac snabdevanja.** Dobavljač nije kompromitovan; napadač napada proizvod neposredno. Razlika od [[Zlonamerni paket|zlonamernog paketa]] je namera: ranjivost je greška, zlonamerni kod je ubačen namerno. Videti [[Napad na lanac snabdevanja softvera]].
- **Zastarela zavisnost** je verzija koja se više ne održava. Ne mora imati poznatu ranjivost, ali kada se ranjivost otkrije, ispravka neće stići.

## Česti propusti i zaštita
- **Organizacija ne zna šta koristi**, posebno tranzitivne zavisnosti, pa ne zna da je pogođena kada se objavi CVE. *Zaštita:* [[Spisak softverskih komponenti]] za svaki artefakt.
- **Provera samo pri izgradnji.** Nova ranjivost može biti objavljena za kod koji se nije menjao i već radi na serveru. *Zaštita:* [[Analiza sastava softvera]] i periodično, nad spiskom komponenti proizvoda u radu.
- **Ispravka postoji, ali se ne instalira**, kao kod Equifax-a. *Zaštita:* postupak sa rokom za ažuriranje prema ozbiljnosti ([[Organizaciona kontrola|organizaciona kontrola]]) i automatski predlozi ažuriranja.
