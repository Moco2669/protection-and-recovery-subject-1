---
tip: pojam
aliases: [Biba integrity model, Biba model]
izvor: 'K. J. Biba, Integrity Considerations for Secure Computer Systems (1977): https://scispace.com/pdf/integrity-considerations-for-secure-computer-systems-1euz8w4arz.pdf'
status: prihvaćeno
sloj: jezgro
---
# Model Biba (Biba integrity model)

## Definicija

Model Biba je [[Model kontrole pristupa|model kontrole pristupa]] koji štiti integritet podataka ograničavanjem pristupa prema nivoima integriteta subjekata i resursa. U strogoj varijanti modela primenjuju se dva osnovna pravila za čitanje i pisanje. **Zabrana čitanja naniže** znači da subjekt ne može da čita resurs nižeg nivoa integriteta od svog. **Zabrana pisanja naviše** znači da subjekt ne može da upisuje podatke u resurs višeg nivoa integriteta od svog.

## Primer

U [[Fakturis|Fakturisu]] zamislimo da potvrđena evidencija uplata ima viši nivo integriteta, a neproverene prijave uplata iz formulara niži nivo. Program za obradu formulara radi na nižem nivou i sistem mu odbija upis u potvrđenu evidenciju. Program koji vodi potvrđenu evidenciju uplata ima viši nivo integriteta od neproverenih prijava iz formulara. Kada program zatraži da pročita takvu prijavu, sistem odbija zahtev zbog razlike u nivoima integriteta.

## Kontraprimer

Fakturis zabrani programu za obradu formulara da upisuje u potvrđenu evidenciju. Ipak, program koji održava evidenciju može da pročita neprovereni unos iz formulara i na osnovu njega označi fakturu kao plaćenu. Sistem sprovodi zabranu pisanja naviše, ali krši zabranu čitanja naniže. Nepotvrđena prijava tako može da promeni stanje potvrđene evidencije.

## Napomene

Biba je opisao više politika integriteta. Ova beleška obrađuje strogu politiku, u kojoj se pristup ograničava prema dodeljenim nivoima integriteta subjekata i resursa. Oba pravila ograničavaju tok informacija sa nižeg ka višem nivou integriteta i time štite od [[Narušavanje integriteta podataka|narušavanja integriteta podataka]] uticajem izvora nižeg nivoa.

U jednoj varijanti (*low-water mark* za subjekte) program sme da pročita podatak nižeg nivoa, ali mu se tada **snižava sopstveni nivo integriteta**. Posle tog čitanja više ne može da upisuje u evidenciju višeg nivoa.

Stroga politika modela Biba je primer [[Obavezna kontrola pristupa|obavezne kontrole pristupa]] u kojem sistem ograničava čitanje i pisanje prema nivoima integriteta subjekata i resursa.
