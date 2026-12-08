---
tip: pojam
aliases: [software dependency, dependency, zavisnost]
izvor: 'SLSA v1.0, Terminology: https://slsa.dev/spec/v1.0/terminology; pip dokumentacija, Dependency Resolution: https://pip.pypa.io/en/stable/topics/dependency-resolution/; npm Docs, package.json dependencies: https://docs.npmjs.com/cli/configuring-npm/package-json#dependencies'
status: predlog
sloj: temelj
---
# Softverska zavisnost (software dependency)

## Definicija
Softverska zavisnost je softverska biblioteka ili drugi paket, odvojen od koda proizvoda, koji [[Softverski proizvod|softverski proizvod]] ugrađuje ili učitava i bez kojeg ne može da se izgradi ili izvršava.

## Primer
U ilustrativnoj postavci, proizvod [[Fakturis|Fakturisa]] napisan je u Python-u. Za pozive [[Spoljni servis|spoljnog servisa]] za naplatu koristi biblioteku `requests`, a za vezu sa [[Baza podataka|bazom]] drajver `psycopg`. To su **direktne** zavisnosti: programeri su ih sami naveli. `requests` za svoj rad koristi `urllib3`, `idna` i druge pakete. To su **tranzitivne** zavisnosti: proizvod ih nije tražio, ali se instaliraju i izvršavaju zajedno sa njim.

Kontraprimer: sama PostgreSQL [[Baza podataka|baza]] nije softverska zavisnost u ovom smislu. To je zasebna komponenta sistema sa kojom proizvod razmenjuje podatke preko mreže. Drajver `psycopg`, koji se izvršava u procesu proizvoda, jeste zavisnost.

## Napomene
- **Kod zavisnosti radi sa pravima proizvoda.** Biblioteka se izvršava u istom procesu, pod istim [[Servisni nalog|nalogom]], i vidi iste promenljive okruženja, datoteke i tajne. Između proizvoda i zavisnosti nema [[Granica poverenja|granice poverenja]] u toku rada, iako je granica postojala kada je paket preuzet.
- **Izvršavanje pri instalaciji.** Neki paketi izvršavaju kod već pri instalaciji (u Python-u `setup.py` kod paketa koji se grade iz izvornog oblika, u npm-u skripte `preinstall` i `postinstall`). Taj kod radi na računaru koji instalira, na CI cevovodu ili na [[Poslovni računar|poslovnom računaru]] programera, pre nego što ijedan test bude pokrenut.
- **Tranzitivnih je više.** Obično ih je više nego direktnih i retko ih iko pregleda. Zbog toga [[Spisak softverskih komponenti]] navodi i njih.
- Razlikuju se zavisnosti potrebne za rad i one potrebne samo za razvoj i izgradnju (alati za testove, kompajleri). Druge ne ulaze u [[Softverski artefakt|artefakt]], ali se izvršavaju u [[Lanac snabdevanja softvera|lancu snabdevanja]].
- „Softverska biblioteka“ je u ovoj bazi pretpostavljen pojam ([[odluke]]). Ova beleška ne definiše biblioteku, nego odnos: biblioteka je zavisnost u odnosu na proizvod koji je koristi.
- **Javne i interne zavisnosti.** Zavisnost ne određuje autor, nego odnos prema proizvodu. Većinu zavisnosti razvili su drugi i preuzimaju se iz javnog registra (`requests`), ali i interni paket organizacije je zavisnost proizvoda koji ga koristi. U ilustrativnoj postavci to je `fakturis-pdf` iz privatnog registra ([[Registar paketa]], [[Napad zabunom zavisnosti]]). Razlikuju se po tome ko kontroliše njihov kod i registar, pa i po tome da li tok od registra prelazi granicu poverenja.
- Zavisnost dolazi iz [[Registar paketa|registra paketa]]. Ako sadrži ranjivost, to je [[Ranjiva zavisnost|ranjiva zavisnost]]; ako sadrži namerno ubačen štetan kod, to je [[Zlonamerni paket|zlonamerni paket]].
