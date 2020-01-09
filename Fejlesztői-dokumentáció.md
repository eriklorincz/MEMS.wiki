

# Felhasznált eszközök:

* Rasbperry Pi 3B+
* IZOKEE RC522 RFID reader
* Adafruit Matrix Keypad
* OV5647 Night Vision Camera
* MPI3508 3.5 inch USB Touch Screen
* 1 db LED
* 2 db ellenállás


* Wiv Tech WH-41 fejhallgató
* Diano CP-668 hangfalpár
* Esperanza EH179 Scream USB asztali mikrofon (2 db)

* Jumper kábelek

# A folyamat:
Hosszú gondolkodás után fogalmazódott meg, hogy mi is legyen az elkészítendő feladat. Ezután be kellett szerezni a nem rendelkezésre álló alkatrészeket: kamera, két mikrofon, mátrix keypad, RFID reader, 3.5 inches kijelző, jumper kábelek.
Miután ezek megérkeztek, megkezdődhetett a fejlesztés.
Először csak a tantárgy repojában lévő példaprogramokkal teszteltem az eszközöket, majd miután már magabiztos voltam a dologban, nekiállhattam a saját projektemnek.
Első lépésben az RFID olvasóval próbálkoztam, de (,mint később kiderült) hibásan forrasztottam a lapra csatlakozó felületet és egy délutánon keresztül kerestem a hibákat a példaprogramokban. Miután meglett, újraforrasztottam és a keypad felé fordítottam figyelmemet. Ez szerencsére teljesen jól dokumentált az interneten, így semmi problémám nem volt vele.
A kamera a Picamera interfészt használja tehát beépített rendszerhívásokkal lehet dolgozni, valamint minden szükséges információ megtalálható a raspberry hivatalos tutorial oldalán.

Következő lépésben jöhettek a hanggal kapcsolatos dolgok. Egy fórumban találtam egy kódot amely egy mikrofonról a hangot szinte késedelem nélkül viszi át az alapértelmezett kimenetre. Innen az lett az ötletem, hogy a külső és belső hangkimenetet egyetlen hangfalpár két csatornája alkothatná, de két bemenetet nem lehet egy kimenetre irányítani így ez a terv nem vállhatott valóra. Néhány további kudarc után a megoldás az lett, hogy egy gombbal lehessen váltani a beszélő felet, és ennek megfelelően a külön fájlokban elhelyezett "stream" programok indulnak el.

Az egész megoldás a 3.5 inches érintőképernyős kijelző köré épült, úgy terveztem a gombok méretét és elhelyezését, valamint ezt terveztem a beltéri input egységnek is. Azonban az érintős funkciója, csak és kizárólag GPIO portokon keresztül működik, ami blokkolja bármilyen más célú használatukat. Így egy külön micro-usb-s töltőről kapja az áramot, a beviteli eszkösz szerepét pedig egy hagyományos egér vette át.


A teljes fejlesztésre jellemző, hogy az egyes alkatrészeket, kódrészleteket külön-külön teszteltem és a főprogramba már csak az általam megfelelőnek ítélt megoldások kerülhettek be.

# A kód:
A fejlesztés során a forráskód 5 db külön fájlba került, ennek okait az egyes fájlok tárgylásánál részletezem.

### csengo.py
A törzsprogram, ez tartalmazza a legtöbb funkcionalitást és fogja össze a többi kódrészletet.

Az importált könyvtárak és hogy mire használtam őket, csoportosítva megtalálhatók a forráskódban.

Ezután a globális változókat inicializáltam.

A következő blokk a függvényeké, de ugorjunk inkább át rajtuk és térjünk vissza szépen megjelenésük, meghívásuk sorrendjében.

Először a pwFileHandle() függvény hívódik meg, ami ellenőrzi, hogy van-e már létrehozott fájl a jelszónak. Ha van, akkor azt használja, ha nincs, létrehoz egyet és beleírja az alapértelmezett jelszót.

Majd gui néven létrehoztam egy Tk ablakot, beállítottam a tulajdonságait és gombokat helyeztem el rajta.

AwayButton megnyomására meghívódik a Gone függvény, ami egyszerűen az IsHome változót állítja 1-re és a gomb feliratát és színét is megváltoztatja. Piros háttéren Home szöveg. Itt a fejlesztésben a logikám az volt, hogy mindig azt mutassa a gomb ami a megnyomást követően aktív lesz. Ismételt megnyomásra visszaállít mindent az eredeti állapotára.

DoorButton megnyomására meghívódik az OpenDoor függvény, ami elindítja az OpenDoor.py scriptet (erről később lesz szó), és meghívja a SaveToPicF() függvényt. Ez TakePic() függvény segítségével készít egy képet a kamerával, melynek neve az aktuális dátum/időpont, és ezt elmenti a megfelelő helyre, valamint beírja a nevet a picfile változóval hivatkozott szövegfájlba.

CallButton parancsa checkPrev(). Ha éppen nem volt aktív a "hívás" akkor a függvény létrehoz egy preview ablakot ami camera által látott képet mutatja, valamint elérhetővé teszi a külső fél számára a kommunikációt stream2.py elindításával (erről is egy kicsit később). Ha aktív volt a "hívás" akkor leállítja a preview ablakot, a változóknak visszaadja a kezdőértéküket és elküldi a KILL signalt stream2.py és stream3.py scripteknek.

SpeakButton parancsa Speak(), ami csak akkor csinál bármit is, ha aktív a "hívás". Ha igen akkor stream2.py és stream3.py között váltogat megnyomásonként, így lehet változtatni, hogy éppen melyik fél mikrofonja legyen aktív.

QuitButton parancsa Close(), ami megállít minden esetlegesen még futó folyamatot (preview, beszéd, és a perifériák érzékelése), visszaállítja az alapértelmezett hang outputot végül bezárja a gui ablakot.

SettingsButton és az ő általa hívott Options() függvénnyel eljutunk egy másik menübe/ablakba.
Az ablak létrehozása az előzőekben ismertetett módon történik.

ButtonBack bezárja az ablakot ezáltal visszatérünk az előző képernyőre.

ButtonNID writeid() függvénye meghívja idread() függvényt ami visszaadja a beszkennelt kártya számát string formátumban, amit aztán az rffile változó által hivatkozott fájlhoz hozzáír.

A számozott gombok segítségével adhatjuk meg az új jelszót a press() függvényen keresztül, ami hozzáírja a megnyomott gomb értékét az equation nevű változóhoz.
Az elfogadás az OK gomb, ezáltal OK() függvénnyel történik, ami az aktuális jelszót egyenlővé teszi a megadott kombinációval.
A CLS gomb és clear() függvény pedig törli equation és expression értékét, így újrakezdhető a bevitel.

ButtonData showData() függvénye database.py scriptet indítja (erről is később).


A fő programrészre visszatérve a következő parancs - gui.after(10, poll) - 10 ms-onként meghívja poll() függvényt, amivel a matrix keypad bevitelei válnak érzékelhetővé és kezelhetővé.

A számgombok megnyomásával pwd értékét változtatjuk, az éppen megnyomott számot hozzáírjuk a változóhoz. Ha pwd éppen egyenlő password-dal akkor meghívódik OpenDoor() függvény, ami készít egy képet (a már ismert módon), majd elindítja OpenDoor.py scriptet (erről később).

A * gomb törli pwd értékét.

A B gomb meghívja checkid() függvényt ami idread() függvény segítségével ellenőrzi, hogy a beszkennelt kártya száma szerepel-e az rffile változó által hivatkozott fájlban. Ha igen meghívódik OpenDoor(). Ha nem létezik ez a fájl nem történik semmi.

Az A gomb a csengetés gombja, meghívódik DoorBell() függvény. Ez készít egy képet (a már ismert módon) lejátsza a beállított hangfájlt (csengőszó), és ha IsHome értéke 1 (lásd AwayButton), meghívja SendEmail() függvényt. Ez a függvény e-mailt küld a beállított e-mail címre, csatolmányként az éppenkészült képpel.

Bármelyik gomb lenyomása után 0.3 másodpercet vár a program, hogy elkerülje a véletlen többszöri bevitelt.

A függvény végén megismételjük az after parancsot, hogy 10ms-enként meghívódjon.

A főrész utolsó érdemi parancsa a gui.mainloop() ezzel elkezdve a grafikus interfész ciklusát valamint az eseményvezérelt programszerkezetet.
Ha ebből kilépünka Quit gombbal, már csak kiírja a program, hogy véget ért, egyértelmű jelzést adva, valamint felszabadítja a használt GPIO portokat (GPIO.cleanup)


### database.py

Ez a settings menüből elérhető ablak, ami a készült képek megjelenítésére alkalmas, azért került külön fájlba, mert túl sok megnyitott ablak egy programból bizonyos esetekben hibákhoz vezethetnek amikre nem találtam megoldást, és csak így működik.

Az importálások mindegyikét láttuk a korábbi fájlban, ezt nem részletezem.

A következő lépés a globális változók inicializálása.

Ezután következhet az ablak, a label és a gombok létrehozása és elhelyezése a már megismert módon.
A kép betöltéséhez az Antialias szűrőt használtam.

A Next és Prev gombok, valamint az általuk meghívott NextPic() és PrevPic() függvények lényegileg megegyeznek egymással és a programtörzs ide vonatkozó részével. Az egyetlen különbség a betöltött kép. NextPic() eggyel növeli, PrevPic() eggyel csökkenti counter értékét (amennyiben az valid), így változtatva, hogy picfile melyik sorában szereplő képet töltik be.

### stream2.py és stream3.py
Egy sor kivételével megegyeznek, mindkettő lehetővé teszi, hogy az egyik oldalon elhelyezett mikrofonból a hang a másik oldalon elhelyezett output eszközön szólaljon meg.
Ezek azért kerültek külön fájlba, mert a raspberry nem képes egyszerre a jack és a hdmi kimeneten is hangot adni, valamint egy fájlban hibákhoz vezet, ha ugyan azt a csatornát akarom használni.

Először be kell állítani a használni kívánt audio outputot. Itt tér el a két fájl egymástól.
os.system("amixer -c 0 cset numid=3 2"), illetve os.system("amixer -c 0 cset numid=3 1")

Ezután létre kell hozni egy input és egy output streamet, majd egy végtelen ciklusban az input adatait az outputra rakja.
Azért használhattam végtelen ciklust, mert a főprogramból mindenképpen KILL signal-lal állítom le.

### OpenDoor.py
Arra való, hogy a zármechanizmust helyettesítő LED-et és az ajtó csukott állapotának érzékelését biztosítsa.
Azért került külön fájlba, mert csengo.py már használ egyfajta GPIO címzést, ami nem kompatibilis az általam ismert módszerek egyikével sem.

Először be állítom a LED-et vezérlő tüskét outputra, az ajtó csukását érzékelő pár egyik tagját inputra, a másikat outputra.
Miután a főprogramból kinyitották az ajtót (elindult ez a program) fel kell oldani a zárat, ezt jelképezi itt a piros LED felgyulladása.
10 másodperc van arra, hogy az ajtót kinyissuk, utána visszazár a zár. Ha a 10 másodperc leteltével az ajtó tárva van akkor nem zár be (ellehetetlenítve a becsukást), hanem addig ismételget egy ciklust, ami lényegében nem csinál semmit, amíg a becsukást érzékelő GPIO tüske LOW értéket kap (az ajtó csukásával zárul az áramkör így HIGH értéket kap).

Ezután kikapcsolja a LED-et és felszabadítja a használt GPIO portokat.







