---
tip: pojam
aliases: [malicious package, zlonamerna zavisnost, malicious dependency]
izvor: 'MITRE CWE-506, Embedded Malicious Code: https://cwe.mitre.org/data/definitions/506.html; MITRE ATT&CK T1195.001, Compromise Software Dependencies and Development Tools: https://attack.mitre.org/techniques/T1195/001/; npm blog, Details about the event-stream incident (2018): https://blog.npmjs.org/post/180565383195/details-about-the-event-stream-incident; OpenSSF, Package Analysis: https://github.com/ossf/package-analysis'
status: predlog
sloj: jezgro
---
# Zlonamerni paket (malicious package)

## Definicija
Zlonamerni paket je paket u [[Registar paketa|registru paketa]] u koji je namerno ubačen kod koji narušava bezbednosna svojstva resursa onoga ko paket instalira ili koristi.

## Primer
event-stream (2018). Popularan npm paket `event-stream` imao je milione preuzimanja nedeljno. Autor, koji ga više nije održavao, predao ga je novom održavaocu koji se ponudio da pomogne. Novi održavalac je dodao zavisnost `flatmap-stream`, a zatim objavio njenu verziju sa šifrovanim kodom. Kod se aktivirao samo u aplikaciji Copay, novčaniku za bitkoin, i krao pristup novčanicima korisnika. Svi koji su koristili `event-stream` preuzeli su taj kod, iako je bio namenjen samo jednoj aplikaciji.

Ilustrativno za [[Fakturis]]: zlonamerni paket instaliran na CI cevovodu pri instalaciji pročita promenljive okruženja, u kojima je token za registar slika, i pošalje ih napadaču. To je [[Narušavanje poverljivosti podataka|narušavanje poverljivosti]] tajne, a napadač zatim može da podmetne svoju sliku.

Kontraprimer: [[Ranjiva zavisnost|ranjiva zavisnost]] nije zlonamerni paket. Greška u njoj nastala je slučajno, a kod u zlonamernom paketu namerno.

## Napomene
- **Sredstvo, ne napad.** Zlonamerni paket je sredstvo napada na lanac snabdevanja, kao što je [[Eksploit|eksploit]] sredstvo za iskorišćavanje ranjivosti. Napad je ceo niz radnji, opisan u belešci [[Napad na lanac snabdevanja softvera]].
- **Kako paket postaje zlonameran:**
  - napadač objavi nov paket čije ime liči na popularno ([[Napad sličnim imenom paketa]]) ili je jednako imenu internog paketa ([[Napad zabunom zavisnosti]])
  - napadač preuzme postojeći paket: ukradenim nalogom održavaoca ili, kao u primeru, tako što ga održavalac sam preda
  - autor sam ubaci štetan kod u svoj paket
- **Kada se kod izvršava.** Najčešće pri instalaciji, preko skripti koje menadžer paketa pokreće ([[Softverska zavisnost]]), ili pri prvom učitavanju biblioteke. Prvo se izvršava na računaru koji instalira, a to je obično CI cevovod ili [[Poslovni računar|poslovni računar]] programera, gde se nalaze tajne.
- **Tipovi pretnji.** Ubačen kod je [[Narušavanje integriteta podataka|narušavanje integriteta]] koda paketa. Posledica zavisi od koda: krađa tajni, zadnja vrata, šifrovanje ili brisanje podataka.
- Registri uklanjaju pakete prijavljene kao zlonamerne, a baze poput OSV ih evidentiraju (prefiks `MAL-`), pa ih [[Analiza sastava softvera|analiza sastava]] može prepoznati. To pomaže tek pošto ih neko otkrije.
