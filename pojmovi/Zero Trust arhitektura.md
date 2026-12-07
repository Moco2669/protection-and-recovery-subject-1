---
tip: pojam
aliases: [Zero Trust Architecture, ZTA]
izvor: 'NIST SP 800-207, Zero Trust Architecture: https://csrc.nist.gov/pubs/sp/800/207/final'
status: prihvaćeno
sloj: front
---
# Zero Trust arhitektura (Zero Trust Architecture, ZTA)

## Definicija

Zero Trust arhitektura je arhitektura zaštite u kojoj sistem odobrava pristup pojedinačnom resursu prema politici koja uzima u obzir identitet subjekta, stanje uređaja, traženi resurs i druge relevantne okolnosti. Pristup se odobrava za konkretnu sesiju i može ponovo da se proceni ako se okolnosti promene. Sama mrežna lokacija ili vlasništvo nad uređajem nije dovoljno za odobravanje pristupa.

## Primer

U [[Fakturis|Fakturisu]] zaposlena iz finansija radi od kuće i traži da preuzme poverljiv izveštaj o uplatama. Sistem proverava njen identitet, odeljenje, oznaku izveštaja i [[Bezbednosno stanje uređaja|bezbednosno stanje laptopa]] prema pravilu iz beleške [[Kontrola pristupa zasnovana na atributima]]. Time stanje uređaja može da utiče na odluku i kada su identitet zaposlene i traženi izveštaj isti. [[Odlučivanje o pristupu i sprovođenje odluke|Policy Engine]] primenjuje [[Algoritam za procenu pristupa|algoritam za procenu pristupa]] na dostupne podatke. Uslovi su ispunjeni, pa odobrava pristup, a [[Odlučivanje o pristupu i sprovođenje odluke|PEP]] ga omogućava na putu do izveštaja.

Dok je sesija još aktivna, zaštitni softver šalje upozorenje da je laptop potencijalno kompromitovan. Politika nalaže da taj signal pokrene [[Kontinuirana verifikacija pristupa|ponovnu procenu pristupa]]. Policy Engine opoziva odobrenje, Policy Administrator nalaže prekid, a PEP ga sprovodi. Tako promena stanja uređaja može da utiče i na pristup koji već traje.

## Kontraprimer

Fakturis proverava ko sme da se poveže na internu mrežu. Aplikacija zatim dozvoljava otvaranje poverljivog izveštaja svakome ko može da joj pristupi sa te mreže. Mrežna lokacija je u tom slučaju dovoljan uslov za pristup izveštaju. Ovaj primer pokazuje kako izgleda pristup koji se oslanja na mrežni perimetar kao glavnu granicu poverenja.

## Napomene

- **Mrežna lokacija može biti jedan od podataka za odluku.** U Zero Trust arhitekturi zaštita se projektuje oko pojedinačnih resursa. Prolazak kroz [[Mrežni prolaz|mrežni prolaz]] ili ulazak u [[Interna mreža|internu mrežu]] sam po sebi ne daje pravo pristupa tim resursima.
- **Pristup se ograničava na potrebne resurse i radnje.** Princip najmanjih privilegija određuje obim prava pristupa. [[Pristup na zahtev i na ograničeno vreme|Pristup na zahtev i na ograničeno vreme (JIT)]] ograničava i period tokom kojeg je posebno pravo dostupno. Pravo po isteku prestaje da važi i kada se stanje uređaja nije promenilo. [Microsoft, principi Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-identity-device-access-policies-overview)
- **Pretpostavka kompromitovanja** (*Assume Breach*) znači da se zaštita projektuje uz mogućnost da je neki nalog ili uređaj već kompromitovan. [[Mikrosegmentacija]] ograničava do kojih drugih servisa kompromitovana komponenta može direktno da dođe. U primeru Fakturisa servis za podršku nema direktnu mrežnu vezu sa evidencijom uplata. [Microsoft, principi Zero Trust](https://learn.microsoft.com/security/zero-trust/zero-trust-overview)
- **Pristup zasnovan na kontekstu** (*Context-Aware Access*) uzima u obzir okolnosti konkretnog zahteva, poput stanja uređaja, mrežne lokacije ili načina potvrde identiteta. U primeru iz [[Kontrola pristupa zasnovana na atributima|ABAC beleške]] ista zaposlena može dobiti različitu odluku za isti izveštaj u zavisnosti od uređaja sa kojeg pristupa. [Google Cloud, Context-Aware Access](https://docs.cloud.google.com/architecture/secure-apps-resources-using-context-aware-access)
- **Monitoring obezbeđuje podatke za ponovnu procenu pristupa.** Upozorenja o stanju uređaja i podaci iz [[Sistem za zapise o radu|sistema za zapise o radu]] mogu da pruže signal da treba preispitati aktivnu sesiju. Politika određuje kada se odluka ponovo procenjuje i kakvu meru sistem sprovodi. [CISA, Zero Trust Maturity Model, odeljak 5.6](https://www.cisa.gov/sites/default/files/2023-04/zero_trust_maturity_model_v2_508.pdf#page=29)
