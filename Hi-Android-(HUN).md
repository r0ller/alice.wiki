Hi app indítása hangutasításra:

Mivel ez a funkció még hiányzik, más appokkal együtt oldható csak meg. Az alábbiakban röviden leírom mi a teendő, ha valaki egy másik háttérben figyelő appal szeretné indítani az alkalmazást. Én az utter! és az automate appokat próbáltam ki, de biztos van még ezer másik amivel ugyanezt el lehet érni.

1) Telepítsd az utter! és az automate appokat. Az utter!-nek van egy újabb verziója is (Saiy), de azt nem próbáltam ki.
2) Az automate-ben hozz létre egy új flow-t és nevezd el.
3) A kezdő action block alá illessz be egy "App start" blokkot és állítsd be az alábbi mezőket:

    * package: com.brandall.nutter <-Ehhez szimplán ki kell választani az utter!-t a mező által felkínált listából.

    * activity class: com.brandall.nutter.EIH <-Szintén a mező által felkínált listából, az utter! alatt elérhető activity neve.

    * Extras: {"command": as Int: 3, "password": "jelszó"} <-Ezt a jelszót kell később beállítani az utter!-ben is. 

x) Az utter!->Settings->Power User->User Password menüpontban állíts be egy jelszót.
y) Az utter!->Customisation->Create Commands menüpontban vegyél fel egy parancsot "Application Shortcut" actionként az "Automate flow"-hoz társítva. A parancs lehet egyszerűen pl. "hi".
 
