---
tip: pojam
aliases: [software artifact, build artifact, artefakt, artefakt izgradnje]
izvor: 'SLSA v1.0, Terminology (artifact, build): https://slsa.dev/spec/v1.0/terminology; NIST SP 800-218, SSDF, PS.2 i PS.3: https://csrc.nist.gov/pubs/sp/800/218/final; OCI Image Format Specification, Descriptor (digest): https://github.com/opencontainers/image-spec/blob/main/descriptor.md'
status: predlog
sloj: temelj
---
# Softverski artefakt (software artifact)

## Definicija
Softverski artefakt je datoteka ili skup datoteka nastao izgradnjom iz izvornog koda i [[Softverska zavisnost|zavisnosti]], u obliku u kojem se čuva, prenosi i postavlja na [[Server|server]] radi izvršavanja.

## Primer
CI cevovod [[Fakturis|Fakturisa]] iz koda u [[Repozitorijum izvornog koda|repozitorijumu]] i preuzetih Python paketa gradi kontejnersku sliku `fakturis:2026.12.1`. Slika sadrži kod proizvoda, sve zavisnosti i deo [[Sistemsko okruženje|sistemskog okruženja]]. Čuva se u registru slika, a aplikacioni server je preuzima i pokreće kao [[Kontejner|kontejner]]. Ta slika je artefakt. Ilustrativno: ako bi Fakturis imao i desktop klijent za knjigovođu, njegov instalacioni program bio bi drugi artefakt istog lanca.

Kontraprimer: izvorni kod u repozitorijumu nije artefakt, jer nije nastao izgradnjom i ne postavlja se na server u tom obliku. Datoteka `requirements.txt` takođe nije, jer samo opisuje šta treba preuzeti.

## Napomene
- **Na serveru radi artefakt, ne repozitorijum.** Pregled koda (code review) proverava repozitorijum. Ako se artefakt razlikuje od onoga što bi iz pregledanog koda nastalo, pregled tu razliku ne vidi. To koristi [[Kompromitovanje izgradnje]].
- **Paket iz registra je artefakt drugog lanca.** [[Softverska zavisnost]] preuzeta iz [[Registar paketa|registra paketa]] je artefakt koji je izgradio njen autor, najčešće druga organizacija. Lanac jednog proizvoda tako sadrži artefakte iz mnogo tuđih lanaca.
- **Oznaka i otisak.** Artefakt se imenuje oznakom (`fakturis:2026.12.1`, `latest`) i identifikuje otiskom, [[Kriptografska heš funkcija|hešom]] sadržaja (`sha256:…`). Oznaka može kasnije da pokazuje na drugi sadržaj, a otisak ne. Kontrole koje treba da utvrde *koji tačno* artefakt se pokreće oslanjaju se na otisak: [[Zaključavanje verzija zavisnosti]] i [[Potpisivanje artefakata]].
- U nekim izvorima (SSDF, SLSA) „artefakt“ ima šire značenje i obuhvata i izvorni kod, zapise o izgradnji i dokumentaciju. U ovoj bazi označava samo proizvod izgradnje.
- [[Spisak softverskih komponenti]] opisuje sastav jednog artefakta.
