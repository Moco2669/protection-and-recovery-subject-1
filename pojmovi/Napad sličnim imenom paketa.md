---
tip: pojam
aliases: [typosquatting, napad slovnom greškom]
izvor: 'MITRE ATT&CK T1195.001: https://attack.mitre.org/techniques/T1195/001/; Ohm et al., Backstabber''s Knife Collection: A Review of Open Source Software Supply Chain Attacks (DIMVA 2020): https://arxiv.org/abs/2005.09535; npm Docs, Package name guidelines: https://docs.npmjs.com/package-name-guidelines'
status: predlog
sloj: jezgro
---
# Napad sličnim imenom paketa (typosquatting)

## Definicija
Napad sličnim imenom paketa je [[Napad na lanac snabdevanja softvera|napad na lanac snabdevanja]] u kome napadač u javni [[Registar paketa|registar paketa]] objavi [[Zlonamerni paket|zlonamerni paket]] pod imenom sličnim imenu popularnog paketa i čeka da ga programer ili alat greškom instalira umesto pravog.

## Primer
crossenv (npm, 2017). Popularan paket `cross-env` služi za podešavanje promenljivih okruženja. Napadač je objavio paket `crossenv`, bez crtice, koji je radio isto što i pravi, ali je pri instalaciji slao napadaču sve promenljive okruženja računara, među njima i pristupne tokene. Isti nalog objavio je oko 40 paketa sa imenima sličnim drugim popularnim paketima; npm ih je uklonio posle dve nedelje. Programer koji je zaboravio crticu nije primetio ništa, jer je alat radio.

Ilustrativno za [[Fakturis]]: Milan dodaje biblioteku i u `requirements.txt` upiše `reqeusts` umesto `requests`. Ako u registru postoji paket sa tim imenom, CI cevovod ga instalira.

Kontraprimer: kod [[Napad zabunom zavisnosti|napada zabunom zavisnosti]] ime napadačevog paketa jednako je imenu pravog, a grešku pravi menadžer paketa, ne čovek.

## Napomene
- **Načini građenja imena:** slovna greška ili zamenjena slova (`reqeusts`), izostavljena ili dodata crtica (`crossenv`), dodat deo imena (`python3-dateutil` umesto `python-dateutil`, PyPI 2019), drugi redosled reči, naziv iz drugog ekosistema (ime poznatog npm paketa objavljeno na PyPI).
- **Lažno predstavljanje.** Paket se izdaje za drugi, pa je ovo oblik [[Lažno predstavljanje|lažnog predstavljanja]]: programer prihvata pogrešno poreklo koda.
- **Paket često radi.** Napadački paket često zavisi od pravog ili kopira njegov kod, tako da proizvod radi i greška se ne primećuje.
- **Izmišljena imena.** Asistenti za programiranje zasnovani na jezičkim modelima ponekad predlažu nepostojeće pakete. Ako napadač objavi paket pod tim imenom, programer koji prihvati predlog instalira ga. Za ovu varijantu koristi se naziv „slopsquatting“.
- npm odbija nova imena paketa koja se od postojećih razlikuju samo interpunkcijom. To otežava neke varijante, ali ne i slovne greške.
- **Interpunkcija na PyPI-ju ne pravi novo ime.** Pri poređenju imena PyPI ne razlikuje velika i mala slova, a crticu, donju crtu i tačku svodi na isti znak (PEP 503). Zato su `python-dateutil` i `python_dateutil` isto ime, a ne dva paketa sličnih imena.

## Zaštita
- Nova direktna zavisnost dodaje se kroz pregled izmene. Pri pregledu se proveravaju tačno ime i izvor paketa (stranica projekta, broj preuzimanja, održavaoci).
- [[Zaključavanje verzija zavisnosti|Zaključan spisak]] pokazuje u pregledu svaki nov paket, i direktan i tranzitivan, pa nepoznato ime ne ulazi neprimećeno.
- [[Analiza sastava softvera]] upoređuje pakete i sa bazama poznatih zlonamernih paketa.
- Tajne se ne drže u promenljivim okruženja koraka koji instalira pakete; CI dobija samo tajne potrebne tom koraku ([[Skladište tajni]]).
