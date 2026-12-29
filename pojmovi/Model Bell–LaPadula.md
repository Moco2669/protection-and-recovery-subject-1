---
tip: pojam
aliases: [Bell–LaPadula model, BLP]
izvor: 'Bell i LaPadula, Secure Computer System: Unified Exposition and Multics Interpretation (1976): https://csrc.nist.gov/files/pubs/conference/1998/10/08/proceedings-of-the-21st-nissc-1998/final/docs/early-cs-papers/bell76.pdf#page=19'
status: prihvaćeno
sloj: jezgro
---
# Model Bell–LaPadula (Bell–LaPadula model, BLP)

## Definicija

Model Bell–LaPadula je [[Model kontrole pristupa|model kontrole pristupa]] koji štiti poverljivost podataka ograničavanjem čitanja i pisanja prema nivoima poverljivosti. Subjekt može da radi na nivou koji je jednak ili niži od maksimalnog nivoa za koji je ovlašćen. Dva osnovna pravila primenjuju se prema njegovom trenutnom nivou rada. **Zabrana čitanja naviše** sprečava čitanje resursa višeg nivoa poverljivosti, a **zabrana pisanja naniže** sprečava pisanje u resurs nižeg nivoa poverljivosti.

## Primer

U [[Fakturis|Fakturisu]] zamislimo dva nivoa poverljivosti. „Interno“ je niži nivo, a „poverljivo“ viši. Mesečni obračun zarada nosi oznaku „poverljivo“, dok izveštaj koji čita korisnička podrška nosi oznaku „interno“.

Jelena ima ovlašćenje samo za nivo „interno“, pa sistem odbija njen zahtev da pročita obračun zarada. Milan je ovlašćen za nivo „poverljivo“. Dok radi na nivou „interno“, sistem mu odbija čitanje obračuna. Kada radi na nivou „poverljivo“, može da pročita obračun ako ima pravo čitanja, a sistem mu odbija upis u interni izveštaj.

## Kontraprimer

Fakturis pri otvaranju obračuna zarada proverava trenutni nivo rada, pa Jelena na nivou „interno“ ne može da ga otvori. Milan radi na nivou „poverljivo“ i otvara obračun. Sistem mu zatim u istoj sesiji dopušta da upiše iznose u interni izveštaj koji Jelena čita. Sistem u ovom slučaju sprovodi zabranu čitanja naviše, ali krši zabranu pisanja naniže.

## Napomene

Čitanjem informacije prelaze sa resursa na subjekt, a pisanjem sa subjekta na resurs. Zabrana čitanja naviše sprečava da informacije sa višeg nivoa poverljivosti dođu do subjekta koji trenutno radi na nižem nivou. Zabrana pisanja naniže sprečava da informacije koje subjekt obrađuje na višem nivou budu upisane u resurs nižeg nivoa. Takav upis može dovesti do [[Narušavanje poverljivosti podataka|narušavanja poverljivosti podataka]] ako resurs nižeg nivoa mogu da čitaju subjekti bez ovlašćenja za te informacije.

Bell–LaPadula je model [[Obavezna kontrola pristupa|obavezne kontrole pristupa]] u kojem se ograničenja toka informacija određuju prema uređenim nivoima poverljivosti.
