---
tip: pojam
aliases: [DevSecOps, development security operations]
izvor: 'NIST SP 800-204C, Implementation of DevSecOps for a Microservices-based Application with Service Mesh: https://csrc.nist.gov/pubs/sp/800/204/c/final; NIST SP 800-218, SSDF: https://csrc.nist.gov/pubs/sp/800/218/final; OWASP DevSecOps Guideline: https://owasp.org/www-project-devsecops-guideline/'
status: predlog
sloj: front
---
# DevSecOps (development, security, operations)

## Definicija
DevSecOps je način organizovanja razvoja i rada [[Softverski proizvod|softverskog proizvoda]] u kome su bezbednosne kontrole ugrađene u CI cevovod i svakodnevni rad tima, pokreću se automatski pri svakoj izmeni koda, a za bezbednost su zajedno odgovorni razvoj, bezbednost i operacije.

## Primer
Ilustrativni cevovod [[Fakturis|Fakturisa]], pokrenut pri svakom predlogu izmene u GitLab-u:

1. Statička analiza koda traži, na primer, [[Injekciona ranjivost|injekcione ranjivosti]], a provera tajni traži lozinke i ključeve upisane u kod.
2. Zavisnosti se instaliraju po [[Zaključavanje verzija zavisnosti|zaključanom spisku]] sa hešovima.
3. [[Analiza sastava softvera]] traži [[Ranjiva zavisnost|ranjive zavisnosti]].
4. Posle spajanja: izgradnja slike u izdvojenom okruženju, izrada [[Spisak softverskih komponenti|spiska komponenti]] i [[Potpisivanje artefakata|potpisivanje]].
5. Server pokreće samo potpisanu sliku. Jednom dnevno se spiskovi slika u radu ponovo proveravaju.

Izmena koja ne prođe korake 1–3 ne može da se spoji. Pravilo je dogovoreno u firmi, a cevovod ga sprovodi. Fakturis ima jednog administratora, Stefana, pa bez automatizacije ove provere ne bi niko radio pri svakoj izmeni.

Kontraprimer: firma koja jednom godišnje, pre velikog izdanja, naruči penetracioni test ne radi po DevSecOps-u. Bezbednost je tada zasebna faza na kraju, koju radi neko van tima, a izmene između dva testa niko ne proverava. Penetracioni test može biti dopuna DevSecOps-u, ali ga ne zamenjuje.

## Napomene
- **Nije jedna kontrola.** DevSecOps nije alat, nego način rada koji povezuje više kontrola. Pravila (šta mora da prođe pre spajanja, ko odgovara za nalaz, u kom roku se ispravlja) su [[Organizaciona kontrola|organizaciona kontrola]], a provere koje cevovod izvršava su [[Tehnička kontrola|tehničke kontrole]]: [[Preventivna kontrola|preventivne]] kada zaustave izmenu, [[Detektivna kontrola|detektivne]] kada proveravaju proizvod koji već radi.
- **„Shift left“.** Provere se pomeraju ka početku razvoja, „ulevo“ na vremenskoj liniji. Greška pronađena u predlogu izmene ispravlja se pre nego što stigne na server.
- **DevOps i Sec.** DevOps je spajanje razvoja i operacija sa automatskom isporukom. DevSecOps tome dodaje bezbednost kao deo istog procesa, a ne kao kontrolu posle njega.
- **Cevovod postaje meta.** Kada sve provere i potpisivanje rade u cevovodu, ko kontroliše cevovod, kontroliše i šta se isporučuje. Zato DevSecOps uključuje i zaštitu samog sistema za izgradnju ([[Kompromitovanje izgradnje]]).
- **Lanac snabdevanja.** Kontrole ove grane pokrivaju karike [[Lanac snabdevanja softvera|lanca snabdevanja]]: zavisnosti, izgradnju i artefakt. DevSecOps je način da se pokreću svaki put, a ne samo kad se neko seti.
- Da li su SAST, DAST i pentest u cevovodu detektivne ili preventivne kontrole, otvoreno je pitanje u [[odluke]].
