---
tip: pojam
aliases: [artifact signing, code signing, potpisivanje koda]
izvor: 'NIST, Security Considerations for Code Signing (2018): https://csrc.nist.gov/pubs/other/2018/01/26/security-considerations-for-code-signing/final; Sigstore, cosign: https://docs.sigstore.dev/cosign/signing/overview/; SLSA v1.0, Threats & mitigations: https://slsa.dev/spec/v1.0/threats'
status: predlog
sloj: jezgro
---
# Potpisivanje artefakata (artifact signing)

## Definicija
Potpisivanje artefakata je [[Tehnička kontrola|tehnička]] i [[Preventivna kontrola|preventivna kontrola]] u kojoj organizacija posle izgradnje [[Digitalni potpis|digitalno potpiše]] [[Softverski artefakt|softverski artefakt]] svojim privatnim ključem, a komponenta koja artefakt postavlja ili pokreće pre toga proveri potpis odgovarajućim javnim ključem i odbije artefakt čiji potpis nije ispravan.

## Primer
U poslednjem koraku CI cevovoda [[Fakturis|Fakturisa]] alat `cosign` potpisuje otisak (digest) slike `fakturis:2026.12.1` ključem koji cevovod dobija iz [[Skladište tajni|skladišta tajni]], samo za taj korak. Potpis se čuva u registru slika, uz sliku. Na aplikacionom [[Server|serveru]] skripta za postavljanje najpre izvršava `cosign verify` sa javnim ključem firme, a sliku pokreće samo ako provera prođe.

Napadač koji je ukrao token za registar slika i postavio svoju sliku pod istom oznakom nema privatni ključ. Provera ne prolazi i server zadržava staru verziju.

Kontraprimer: SHA-256 heš objavljen na istoj stranici sa koje se preuzima program nije potpisivanje. Napadač koji može da zameni program na toj stranici može da zameni i heš. [[Kriptografska heš funkcija|Heš]] otkriva slučajno oštećenje pri preuzimanju, a potpis i namernu izmenu, jer bez privatnog ključa ne može da se napravi.

## Napomene
- **Šta potpis tvrdi.** Ispravan potpis potvrđuje da artefakt nije menjan posle potpisivanja i da ga je potpisao vlasnik ključa ([[Digitalni potpis]]). Ne potvrđuje da je artefakt bezbedan, niti da je nastao iz pregledanog koda. SolarWinds je svoj kompromitovan artefakt potpisao ispravno ([[Kompromitovanje izgradnje]]).
- **Potpisuje se otisak, ne oznaka.** Oznaka slike (`2026.12.1`, `latest`) može da pređe na drugi sadržaj, a otisak ne ([[Softverski artefakt]]).
- **Provera je obavezan deo.** Kontrola deluje samo ako komponenta koja pokreće artefakt odbija nepotpisane. U Kubernetes-u to radi pravilo za prijem (admission policy).
- **Izjava o poreklu.** Osim samog artefakta, sistem za izgradnju može da potpiše i izjavu iz kog commit-a i kojim koracima je artefakt nastao (SLSA provenance), kao i [[Spisak softverskih komponenti]]. Tada server može da proveri i *odakle* artefakt dolazi, a ne samo *ko* ga je potpisao.
- **Potpisivanje bez trajnog ključa.** Sigstore izdaje kratkotrajan [[Digitalni sertifikat|sertifikat]] vezan za identitet (nalog programera ili cevovoda) i beleži potpis u javni dnevnik. Organizacija tada ne čuva dugotrajan privatni ključ, ali mora tačno da zada čiji je potpis prihvatljiv.
- Isto načelo koriste i registri paketa (npm provenance, PyPI attestations) i sistemi za ažuriranje programa ([[Digitalni potpis]], Primer).

## Česti propusti i zaštita
- **Server ne proverava potpis**, ili ga proverava samo u upozoravajućem režimu. *Zaštita:* provera blokira pokretanje, i proverava se da je zaista uključena.
- **Prihvata se bilo koji ispravan potpis.** Kod Sigstore-a svako može dobiti ispravan potpis za svoj identitet. *Zaštita:* provera zadaje tačan identitet potpisnika, na primer cevovod Fakturisa sa grane `main`.
- **Ključ je dostupan svim koracima cevovoda**, pa ga može ukrasti [[Zlonamerni paket|zlonamerni paket]] instaliran u ranijem koraku. *Zaštita:* ključ samo u koraku potpisivanja, iz [[Skladište tajni|skladišta tajni]] ili hardverskog modula.
