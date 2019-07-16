U šestoj sedmici, zaključno sa 24. decembrom 2018, projekat je dopunjen na sledeći način:
* dodat meni sa događajima koji nisu u vezi sa kretanjem,
  * ovime su ušli u igru planirani događaji miša,
* precizniji modeli resetovanja oka i kotrljanja klikera,
  * ovime je uključena korisnički definisana matrica transformacije,
* ubačena ograničenja prilikom promene veličine prozora,
* poboljšana provera prilikom čitanja sačuvane igre.

Od detalja manje bitnih za suštinu projekta, odrađeno je i ovo:
* debag režim postao žičani, a zatim ikosaedarski,
* čuvanje i staza izdvojeni u zasebne datoteke i zaglavlja,
* događaji tastature objedinjeni preko stanja tipki,
* fullscreen režim rešen preko ugrađenih funkcija,
* još informativniji dokumentacioni komentari,
* eksperimentisanje sa osvetljenjem i drugim.

Ovime je donekle ispunjeno ono što je planirano za ovu sedmicu razvoja, zapravo jedino deo koji se tiče uključivanja miša u program. Ipak, sedmica je bila uspešna, pošto je eksperimentisane sa osvetljenjem, kao i drugim stvarima poput modelovanja kretanja, skoka (sinusoidna funkcija), kotrljanja i resetovanja oka (translacije kamere) pomoglo u izradi kolokvijuma, koji je stoga, nadamo se, dobro prošao.

Do završetka projekta, koji se očekuje do Nove godine, planirano je sledeće:
* konačno definisanje terena i cilja igre:
   * učitavanje staze iz datoteke i njeno postavljanje na scenu,
   * pravljenje matrice i cele mehanike sudara (kolizija) na osnovu staze,
* ispis pomoću bitmapa (FPS, čestitke, game over, poruke o sačuvanoj i učitanoj igri...),
* teksture i detaljnije modelovanje klikera preko parametrizovanih površi.

Stanje programa nakon šeste sedmice:

[[https://github.com/matfija/Klikerche/blob/master/snimci/06_(2018-12-24).gif|alt=Gif za šestu sedmicu|height=500px]]
