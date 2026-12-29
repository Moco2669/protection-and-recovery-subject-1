---
tip: pojam
aliases: [dependency confusion, substitution attack, napad zamenom zavisnosti]
izvor: 'Alex Birsan, Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies (2021): https://medium.com/@alex.birsan/dependency-confusion-4a5d60fec610; pip dokumentacija, --extra-index-url: https://pip.pypa.io/en/stable/cli/pip_install/#cmdoption-extra-index-url; PyTorch, Compromised PyTorch-nightly dependency chain (2022): https://pytorch.org/blog/compromised-nightly-dependency/; Microsoft, 3 Ways to Mitigate Risk When Using Private Package Feeds (2021)'
status: predlog
sloj: jezgro
---
# Napad zabunom zavisnosti (dependency confusion)

## Definicija
Napad zabunom zavisnosti je [[Napad na lanac snabdevanja softvera|napad na lanac snabdevanja]] u kome napadač u javni [[Registar paketa|registar paketa]] objavi [[Zlonamerni paket|zlonamerni paket]] pod imenom internog paketa organizacije, sa višim brojem verzije, pa menadžer paketa koji pretražuje i privatni i javni registar preuzme napadačev paket umesto internog.

## Primer
Ilustrativno za [[Fakturis]]: interni paket `fakturis-pdf`, verzija 1.4.2, nalazi se u privatnom registru na GitLab-u. CI cevovod instalira zavisnosti komandom:

```
pip install --extra-index-url https://gitlab.fakturis.local/api/v4/projects/12/packages/pypi/simple fakturis-pdf
```

`pip` tada pretražuje i PyPI i privatni registar, i bira najvišu verziju koju nađe u bilo kom od njih. Napadač, koji je ime `fakturis-pdf` video u poruci o grešci objavljenoj na forumu, objavi na PyPI paket `fakturis-pdf` verzije 99.0.0. Sledeća izgradnja instalira napadačev paket, a njegov kod se izvršava na CI cevovodu i ulazi u [[Softverski artefakt|artefakt]].

Stvaran slučaj: Alex Birsan je 2021. ovim postupkom, uz dozvolu i nagrade iz programa za prijavu grešaka, izvršio kod u više od 35 organizacija, među kojima su Apple, Microsoft i PayPal. Imena internih paketa pronašao je u javno dostupnim datotekama `package.json`. Njegov paket je samo javljao da je instaliran. U decembru 2022, paket `torchtriton` objavljen na PyPI istim postupkom zamenio je istoimenu zavisnost noćnih verzija PyTorch-a i slao podatke sa računara na kojima je instaliran.

Kontraprimer: [[Napad sličnim imenom paketa|napad sličnim imenom paketa]] koristi ime koje se razlikuje od pravog i čeka grešku čoveka. Ovde je ime tačno, a grešku pravi alat koji ne zna kom registru ime pripada.

## Napomene
- **Uzrok je pravilo izbora.** Menadžer paketa ime tretira kao jedinstveno u svim registrima koje pretražuje i bira najvišu verziju. Ne zna da ime `fakturis-pdf` pripada samo privatnom registru.
- **Ime nije tajna.** Imena internih paketa curi kroz poruke o greškama, javne repozitorijume, objavljene JavaScript datoteke i oglase za posao. Napad ne zahteva upad u sistem organizacije.
- **Granica poverenja.** Privatni i javni registar su sa različitih strana [[Granica poverenja|granice poverenja]], ali menadžer paketa ih spaja u jedan spisak. Odluka o tome odakle sme da dođe koji paket ne postoji, pa je donosi broj verzije.
- Ovo je oblik [[Lažno predstavljanje|lažnog predstavljanja]]: napadačev paket nastupa pod identitetom internog.

## Zaštita
- Alati pretražuju samo jedan izvor: privatni registar koji interne pakete čuva sam, a javne preuzima kao posrednik. U `pip`-u se koristi `--index-url` umesto `--extra-index-url`.
- Organizacija rezerviše svoj prostor imena u javnom registru (u npm-u opseg `@fakturis/`), ili objavi prazne pakete pod internim imenima.
- [[Zaključavanje verzija zavisnosti]] sa hešovima: paket 99.0.0 nema zapisani heš, pa ga `pip --require-hashes` odbija.
- [[Analiza sastava softvera]] upozorava kada se interno ime pojavi u javnom registru.
