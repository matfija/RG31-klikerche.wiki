U četvrtoj sedmici, zaključno sa 10. decembrom 2018, projekat je dopunjen na sledeći način:
* implementiran skok klikera,
* započeto rešavanje problema kotrljanja,
* dodate dve toggle opcije:
  * režim prikaza: windowed vs. fullscreen,
  * pauza: aktivna vs. pasivna animacija.

Od detalja manje bitnih za suštinu projekta, odrađeno je i ovo:
* povratak na žičanu sferu i teren radi boljeg testiranja,
* sitne, ali bitne optimizaciono-logističke dorade:
  * zamena nekih makroa enumima,
  * razrešavanje rekurzivnih makroa,
  * ubacivanje iscrtavanja staze u listu,
  * rasterećenje struktura oka i klikera,
  * izbačeno neprirodno svetlo,
* malo detaljniji komentari i objašnjenja logike iza koda,
* robusnije linkovanje za npr. sisteme sa X11R6,
* famozni ANSI standard, bez posebnog razloga. 😃

Ovime, nažalost, nije ispunjeno sve što je planirano za ovu sedmicu razvoja, ali su zato usput odrađene neke neplanirane stvari, kao što su već pomenute toggle opcije i ovi optimizaciono-logistički tweakovi, koji su znatno poboljšali izvršavanje programa i otklonili dosadašnje kočenje i seckanje, uprkos i dalje slabim tehničkim karakteristikama virtuelne mašine.

U toku pete sedmice očekuje se nešto od narednog:
* razrešenje problema kotrljanja,
* proširenje i upotpunjavanje terena,
* možda neki događaj miša,
* možda pravljenje eksplicitnog tajmera.

Otprilike je poznat i spisak planiranih funkcionalnosti do završetka projekta, koji se očekuje do Nove godine ili Božića, kad već bude kraj za januarski rok:
* učitavanje staze iz datoteke,
* možda čak više nivoa, preko globalnog brojača,
* pravljenje matrice kolizija na osnovu staze,
* ispis pomoću bitmapa (FPS, čestitke, game over...),
* teksture i detaljnije modelovanje klikera.

Stanje programa nakon četvrte sedmice:

[[https://github.com/matfija/Klikerche/blob/master/snimci/04_(2018-12-10).gif|alt=Gif za četvrtu sedmicu|height=500px]]
