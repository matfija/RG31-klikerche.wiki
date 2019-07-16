U drugoj sedmici, zaključno sa 15. novembrom 2018, projekat je dorađen na sledeći način:
* omogućeno kretanje oka u svim pravcima, pa i više istovremeno:
  * kamera se sada može kretati i dijagonalno, a ne samo po glavnim pravcima,
  * kamera se sada može udaljavati i približavati objektu (treći parametar sfernih koordinata),
* restrukturiran i modularizovan izvorni kod, zarad lakšeg daljeg rada:
  * enkapsulirani oko i kliker u strukture i svoja zaglavlja/biblioteke,
  * izdvojene bliske radnje (npr. inicijalizacija Gluta) u funkcije i biblioteke.

Ovime je ispunjeno sve, pa i više nego što je planirano za ovu sedmicu razvoja.

U toku treće sedmice očekuje se uvođenje sledeće funkcionalnosti:
* implementacija terena odnosno staze i kretanja po njemu.

U planu su još neke sitne dorade i odlučnija modularizacija, što uključuje:
* uklanjanje svih magičnih brojeva,
* potpuno rasterećenje funkcije main,
* animiranje resetovanja oka.

Stanje programa nakon druge sedmice:

[[https://github.com/matfija/klikerche/blob/master/snimci/02_(2018-11-15).gif|alt=Gif za drugu sedmicu|height=500px]]
