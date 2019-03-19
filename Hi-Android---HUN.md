A hi app indítása hangutasításra:

Mivel ez a funkció még hiányzik, más appokkal együtt oldható csak meg. Az alábbiakban röviden leírom mi a teendő, ha valaki egy másik háttérben figyelő appal szeretné indítani az alkalmazást. Én az utter! és az automate appokat próbáltam ki, de biztos van még ezer másik amivel ugyanezt el lehet érni.

Frissítés: Mivel az utter! úgy tűnik már nem elérhető a Play Storeban egy általam még nem próbált de jónak tűnő választás az AutoVoice lehet, amihez viszont automate helyett Tasker kell.

1) Telepítsd az utter! és az automate appokat. Az utter!-nek van egy újabb verziója is (Saiy), lehet azzal is működik a dolog.
2) Az automate-ben hozz létre egy új flow-t és nevezd el.
3) A kezdő "Flow beginning" blokk alá illessz be egy "App start" blokkot és állítsd be az alábbi mezőket majd a done-ra bökve lépj vissza a flow-ba:

    * package: com.brandall.nutter <-Ehhez szimplán ki kell választani az utter!-t a mező által felkínált listából.

    * activity class: com.brandall.nutter.EIH <-Szintén a mező által felkínált listából, az utter! alatt elérhető activity neve.

    * Extras: {"command": as Int: 3, "password": "jelszó"} <-Ezt a jelszót kell később beállítani az utter!-ben is.

4) Kösd össze a "Flow beginning" blokk OK pontját a 3)-ban létrehozott blokk IN pontjával.
5) A 3)-ban létrehozott blokk alá illessz be egy "App start" blokkot és állítsd be az alábbi mezőket majd a done-ra bökve lépj vissza a flow-ba:

    * package: com.bitroller.hi <-Ehhez szimplán ki kell választani a hi-t a mező által felkínált listából.

6) Kösd össze az 3)-ban létrehozott blokk OK pontját az 5)-ben létrehozott blokk IN pontjával.
7) Az 5)-ben létrehozott blokk alá illessz be egy "Call outgoing" blokkot és állítsd be az alábbi mezőket majd a done-ra bökve lépj vissza a flow-ba:

    * proceed: When hung up <-Ezt szimplán ki kell választani a mező által felkínált listából.

8) Kösd össze az 5)-ben létrehozott blokk OK pontját a 7)-ben létrehozott blokk IN pontjával.
9) A 7)-ben létrehozott blokk alá illessz be egy "App start" blokkot és állítsd be az alábbi mezőket majd a done-ra bökve lépj vissza a flow-ba:

    * package: com.brandall.nutter <-Ehhez szimplán ki kell választani az utter!-t a mező által felkínált listából.

    * activity class: com.brandall.nutter.EIH <-Szintén a mező által felkínált listából, az utter! alatt elérhető activity neve.

    * Extras: {"command": as Int: 2, "password": "jelszó"} <-Ezt a jelszót kell később beállítani az utter!-ben is.

10) Kösd össze a 7)-ben létrehozott blokk OK pontját a 9)-ben létrehozott blokk IN pontjával.
11) A pipa ikonra bökve lépj ki a szerkesztésből majd lépj ki az automate-ből.
12) Indítsd el az utter!-t.
13) Az utter!->Settings->Power User->User Password menüpontban állítsd be ugyanazt a jelszót, amit a 3)-as és 9)-es pontban megadtál az automate-ben.
14) Az utter!->Customisation->Create Commands menüpontban vegyél fel egy parancsot "Application Shortcut" actionként az "Automate flow"-hoz, azon belül pedig a 2) pontban létrehozott flow-hoz társítva. A parancs lehet egyszerűen pl. "hi". Meg kell adni még, hogy mit mondjon ha sikerült vagy nem sikerült végrehajtania a parancsot, ami lehet akár "ok"/"nay" is.
15) Ha gondolod, az utter!->Settings->Advanced->Wake-up Configuration menüpontban megváltoztathatod még a kulcsszót, amire az utter! felébred és várja a 14)-ben megadott parancsot valamire, ami magyarosabb (pl. "droid"), nem pedig az alap "wake up". Arra viszont figyelni kell, hogy az utter! nem ért magyarul tehát valami olyasmit kell választani, ami angolul és magyarul kiejtve sem tér el nagyon egymástól. Meg lehet még azt is adni, hogy mit mondjon, ha felébredt mint mondjuk pl. "hello".
16) Az utter!->Settings->Wake-up-Phrase menüponttal aktiválhatod az utter!-t, hogy a háttérben maradva várjon a 15)-ben beállított kulcsszóra.


Némi magyarázat: a 3)-as és 9)-es pont mindössze annyit csinál, hogy jelez az utter!-nek hogy mikor figyeljen ill. ne figyeljen a háttérben. Erre azért van szükség, mert ha ez nem történik meg, akkor amikor a hi elindítaná a google hangfelismerőjét, nem sikerülne mert az utter! lefoglalja a mikrofont. Vagyis a 3)-ban jelzünk az utter!-nek, hogy szüneteljen további utasításig, a 9)-ben meg szólunk, hogy újra övé a pálya. Az egészben az a legnehezebb, hogy jól meg tudja mondani az ember, mikor kell ezt megtenni. Én ezt ebben a példában a 7)-es pontban a kimenő telefonhívás végéhez kötöttem, de nyilván bármi mást ki lehet oda találni.
 
