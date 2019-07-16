U petoj sedmici, zaključno sa 13. decembrom 2018, projekat je dopunjen na sledeći način:
* u potpunosti razrešen problem kotrljanja,
* pređeno sa idle funkcije na eksplicitni tajmer:
  * pritom uzeto u obzir vreme između dva poziva tajmera, čime je uspostavljeno uniformno kretanje (tzv. delta movement) nezavisno od različitih brzina računara,
* ubačena mogućnost čuvanja igre,
* minimalno dorađena staza.

Od detalja manje bitnih za suštinu projekta, odrađeno je i ovo:
* omogućavanje debag režima iscrtavanja,
* dodatno rasterećenje struktura oka, klikera i drugih,
* igranje sa položajem svetla, perspektivom i pogledom:
  * iz ovoga je nastao bonus gif za ovu sedmicu,
* dodatno modularizovan i restrukturiran kod:
  * nove izmene pod uticajem paketnog programiranja,
* dodati komentari i objašnjenja u mejkfajl.

Ovime je većinski ispunjeno ono što je planirano za ovu sedmicu razvoja, a usput su odrađene i neke neplanirane stvari, kao što su već pomenuti delta movement i mogućnost čuvanja igre.

U toku šeste sedmice očekuje se nešto od narednog:
* proširenje i upotpunjavanje terena:
  * učitavanje staze iz datoteke,
  * možda čak više nivoa, preko globalnog brojača,
* možda neki događaj miša.

Otprilike je poznat i spisak planiranih funkcionalnosti do završetka projekta, koji se očekuje do Nove godine ili Božića, kad već bude kraj za januarski rok:
* pravljenje matrice i cele mehanike sudara (kolizija) na osnovu staze,
* ispis pomoću bitmapa (FPS, čestitke, game over, poruke o sačuvanoj i učitanoj igri...),
* teksture i detaljnije modelovanje klikera (preko površi/trouglova i normala).

Iznad (levo) prikazano je stanje programa nakon pete sedmice, a ispod (desno) bonus gif nastao nakon igranja sa pogledom na scenu, kao pokušaj postavljanja fiksiranog oka koje simulira ptičju perspektivu koja liči na kosu ili aksonometrijsku projekciju, a bilo bi postavljeno na tipku „o”:

[[https://github.com/matfija/Klikerche/blob/master/snimci/05_(2018-12-13).gif|alt=Gif za petu sedmicu|height=500px]]
[[https://github.com/matfija/Klikerche/blob/master/snimci/05_bonus.gif|alt=Bonus gif za petu sedmicu|height=500px]]
