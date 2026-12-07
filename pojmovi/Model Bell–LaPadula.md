---
tip: pojam
aliases: [Bell–LaPadula model, BLP]
izvor: 'Bell i LaPadula, Secure Computer System: Unified Exposition and Multics Interpretation (1976): https://csrc.nist.gov/files/pubs/conference/1998/10/08/proceedings-of-the-21st-nissc-1998/final/docs/early-cs-papers/bell76.pdf#page=19'
status: prihvaćeno
sloj: jezgro
---
# Model Bell–LaPadula (Bell–LaPadula model, BLP)

## Definicija

Model Bell–LaPadula je [[Model kontrole pristupa|model kontrole pristupa]] koji štiti poverljivost podataka ograničavanjem čitanja i pisanja prema nivoima poverljivosti. U tu svrhu model primenjuje dva osnovna pravila. **Zabrana čitanja naviše** znači da subjekt ne može da čita resurs čija je oznaka poverljivosti viša od nivoa za koji je ovlašćen. **Zabrana pisanja naniže** znači da subjekt ne može da upisuje podatke u resurs čija je oznaka poverljivosti niža od nivoa na kojem subjekt trenutno radi.

## Primer

U [[Fakturis|Fakturisu]] zamislimo dva nivoa poverljivosti. „Interno“ je niži nivo, a „poverljivo“ viši. Mesečni obračun zarada nosi oznaku „poverljivo“, dok izveštaj koji čita korisnička podrška nosi oznaku „interno“.

Jelena ima ovlašćenje samo za nivo „interno“, pa sistem odbija njen zahtev da pročita obračun zarada. Milan otvara obračun radeći na nivou „poverljivo“. Ako zatim u istoj sesiji pokuša da upiše iznose zarada u interni izveštaj, sistem odbija i taj upis.

## Kontraprimer

Fakturis proverava ovlašćenje pri otvaranju obračuna zarada, pa Jelena ne može da ga otvori. Milan može da ga otvori i potom da upiše iznose u interni izveštaj koji Jelena čita. Sistem u ovom slučaju sprovodi zabranu čitanja naviše, ali krši zabranu pisanja naniže.

## Napomene

Čitanjem informacije prelaze sa resursa na subjekt, a pisanjem sa subjekta na resurs. Zabrana čitanja naviše sprečava da informacije sa višeg nivoa poverljivosti dođu do subjekta koji za taj nivo nema ovlašćenje. Zabrana pisanja naniže sprečava da informacije koje subjekt obrađuje na višem nivou budu upisane u resurs nižeg nivoa. Takav upis može dovesti do [[Narušavanje poverljivosti podataka|narušavanja poverljivosti podataka]] ako resurs nižeg nivoa mogu da čitaju subjekti bez ovlašćenja za te informacije.

Bell–LaPadula je model [[Obavezna kontrola pristupa|obavezne kontrole pristupa]] u kojem se ograničenja toka informacija određuju prema uređenim nivoima poverljivosti.
