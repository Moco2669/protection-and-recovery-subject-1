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

U [[Fakturis|Fakturisu]] zaposlena iz finansija radi od kuće i traži da preuzme poverljiv izveštaj o uplatama. Sistem proverava njen identitet, odeljenje, oznaku izveštaja i bezbednosno stanje laptopa prema pravilu iz beleške [[Kontrola pristupa zasnovana na atributima]]. Uslovi su ispunjeni, pa sistem odobrava pristup izveštaju.

Dok je sesija još aktivna, zaštitni softver šalje upozorenje da je laptop potencijalno kompromitovan. U ovom primeru politika nalaže ponovnu procenu pristupa. Sistem na osnovu novog signala donosi odluku da prekine pristup izveštaju i sprovodi tu odluku.

## Kontraprimer

Fakturis proverava ko sme da se poveže na internu mrežu. Aplikacija zatim dozvoljava otvaranje poverljivog izveštaja svakome ko može da joj pristupi sa te mreže. Mrežna lokacija je u tom slučaju dovoljan uslov za pristup izveštaju. Ovaj primer pokazuje kako izgleda pristup koji se oslanja na mrežni perimetar kao glavnu granicu poverenja.

## Napomene

- **Mrežna lokacija može biti jedan od podataka za odluku.** U Zero Trust arhitekturi zaštita se projektuje oko pojedinačnih resursa. Prolazak kroz [[Mrežni prolaz|mrežni prolaz]] ili ulazak u [[Interna mreža|internu mrežu]] sam po sebi ne daje pravo pristupa tim resursima.
- **Pristup se ograničava na potrebne resurse i radnje.** Princip najmanjih privilegija određuje obim dozvola. Pristup na zahtev i na ograničeno vreme (*Just-in-Time Access*) omogućava da se dozvola dodeli kada je potrebna i da potom istekne. [Microsoft, principi Zero Trust](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-identity-device-access-policies-overview)
- **Pretpostavka kompromitovanja** (*Assume Breach*) znači da se zaštita projektuje uz mogućnost da je neki nalog ili uređaj već kompromitovan. Ograničavanje pristupa i mikrosegmentacija smanjuju broj resursa do kojih kompromitovana komponenta može da dođe. [Microsoft, principi Zero Trust](https://learn.microsoft.com/security/zero-trust/zero-trust-overview)
- **Pristup zasnovan na kontekstu** (*Context-Aware Access*) uzima u obzir okolnosti konkretnog zahteva, poput stanja uređaja, mrežne lokacije ili načina potvrde identiteta. U primeru iz [[Kontrola pristupa zasnovana na atributima|ABAC beleške]] ista zaposlena može dobiti različitu odluku za isti izveštaj u zavisnosti od uređaja sa kojeg pristupa. [Google Cloud, Context-Aware Access](https://docs.cloud.google.com/architecture/secure-apps-resources-using-context-aware-access)
- **Monitoring obezbeđuje podatke za ponovnu procenu pristupa.** Upozorenja o stanju uređaja i podaci iz [[Sistem za zapise o radu|sistema za zapise o radu]] mogu da pruže signal da treba preispitati aktivnu sesiju. Politika određuje kada se odluka ponovo procenjuje i kakvu meru sistem sprovodi. [CISA, Zero Trust Maturity Model, odeljak 5.6](https://www.cisa.gov/sites/default/files/2023-04/zero_trust_maturity_model_v2_508.pdf#page=29)
