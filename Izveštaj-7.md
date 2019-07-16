U sedmoj sedmici, zaključno sa 31. decembrom 2018, projekat je dopunjen na sledeći način:
* kompletirani događaji miša:
  * može se njime igrati paralelno sa tastaturom,
* konačno definisani staza i cilj igre:
  * učitavanje staze iz datoteke i njeno postavljanje na scenu,
  * pravljenje matrice i cele mehanike sudara (kolizija) na osnovu staze,
  * formulacija čitavog gejmpleja zasnovana na stanju igre,
* ubačen ispis teksta pomoću bitmapa:
  * FPS, štoperica, poruke o stanju, čuvanju i čitanju igre,
* dodate teksture i propratna pozadina scene:
  * upotreba GLU-ovih quadric objekata za kliker i pozadinu,
  * ručno iscrtavanje i teksturiranje kvadara koji predstavljaju stazu,
  * upotreba biblioteke SOIL za učitavanje tekstura.

Od detalja manje bitnih za suštinu projekta, odrađeno je i ovo:
* izbačen ikosaedarski režim iscrtavanja,
* ubačeno započinjanje i restartovanje igre,
* dorađeno čuvanje u skladu sa izmenama,
* provera grešaka i oslobađanje resursa,
* ubačeno drugo svetlo, pa su sad dva reflektora,
* animiran pad kako bi bio zanimljiviji.

Ovime je u potpunosti ispunjena zamisao o izgledu i strukturi projekta, pa se ove sedmice on proglašava završenim.

Nažalost, sudari nisu najsavršeniji, pa tako na ćoškovima i uopšteno ivicama prepreka dolazi do presecanja strana prepreke i samog klikera prilikom pada na niže polje; ne i u ambis, pošto je ovo rešeno na bolji način, preko proračunatog odbačaja, koji izgleda previše usiljeno ako se primeni na pad sa prepreke. Međutim, ovo se pokazalo kao komplikovana stvar za popravku, tako da, usled vremenskog ograničenja, nije sasvim rešeno.

Dalje ideje za doradu, ako se ikada ukaže prilika da ovaj prototip postane stvarna igrica:
* rešavanje problematičnih presecanja prilikom pada na niže polje,
* ubacivanje nekih artefakata ili novčića na stazu za skupljanje poena,
* postojanje više matrica u datoteci, a samim tim i više nivoa,
* uključivanje pozadinske muzike i drugih zvukova u igru,
* postojanje konkretnog glavnog menija sa opcijama...

Završno stanje programa nakon sedme sedmice:

[[https://github.com/matfija/Klikerche/blob/master/snimci/07_(2018-12-31).gif|alt=Gif za sedmu sedmicu|height=500px]]
