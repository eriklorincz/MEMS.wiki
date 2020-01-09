

# Felhasznált eszközök:

* Rasbperry Pi 3B+
* IZOKEE RC522 RFID reader
* Adafruit Matrix Keypad
* OV5647 Night Vision Camera
* MPI3508 3.5 inch USB Touch Screen
* 1 db LED
* 2 db 1 kilo Ohm-os ellenállás
* Wiv Tech WH-41 fejhallgató
* Diano CP-668 hangfalpár
* Esperanza EH179 Scream USB asztali mikrofon (2 db)
* Jumper kábelek
* HDMI kábel

# Bekötés
* Pin 12  LED
* Pin 13 Contact Out
* Pin 15 Contact In

![keypad](https://user-images.githubusercontent.com/44705877/72085051-eef2d980-3304-11ea-8334-f0a9c4c32d0b.jpeg)
![rfid](https://user-images.githubusercontent.com/44705877/72085056-f1553380-3304-11ea-9fb3-8e2933f6e2f8.png)


# A folyamat:
Hosszú gondolkodás után fogalmazódott meg, hogy mi is legyen az elkészítendő feladat. Ezután be kellett szerezni a nem rendelkezésre álló alkatrészeket: kamera, két mikrofon, mátrix keypad, RFID reader, 3.5 inches kijelző, jumper kábelek.
Miután ezek megérkeztek, megkezdődhetett a fejlesztés.
Először csak a tantárgy repojában lévő példaprogramokkal teszteltem az eszközöket, majd miután már magabiztos voltam a dologban, nekiállhattam a saját projektemnek.
Első lépésben az RFID olvasóval próbálkoztam, de (,mint később kiderült) hibásan forrasztottam a lapra csatlakozó felületet és egy délutánon keresztül kerestem a hibákat a példaprogramokban. Miután meglett, újraforrasztottam és a keypad felé fordítottam figyelmemet. Ez szerencsére teljesen jól dokumentált az interneten, így semmi problémám nem volt vele.
A kamera a Picamera interfészt használja tehát beépített rendszerhívásokkal lehet dolgozni, valamint minden szükséges információ megtalálható a raspberry hivatalos tutorial oldalán.

Következő lépésben jöhettek a hanggal kapcsolatos dolgok. Egy fórumban találtam egy kódot amely egy mikrofonról a hangot szinte késedelem nélkül viszi át az alapértelmezett kimenetre. Innen az lett az ötletem, hogy a külső és belső hangkimenetet egyetlen hangfalpár két csatornája alkothatná, de két bemenetet nem lehet egy kimenetre irányítani így ez a terv nem vállhatott valóra. Néhány további kudarc után a megoldás az lett, hogy egy gombbal lehessen váltani a beszélő felet, és ennek megfelelően a külön fájlokban elhelyezett "stream" programok indulnak el.

Az egész megoldás a 3.5 inches érintőképernyős kijelző köré épült, úgy terveztem a gombok méretét és elhelyezését, valamint ezt terveztem a beltéri input egységnek is. Azonban az érintős funkciója, csak és kizárólag GPIO portokon keresztül működik, ami blokkolja bármilyen más célú használatukat. Így egy külön micro-usb-s töltőről kapja az áramot, a beviteli eszkösz szerepét pedig egy hagyományos egér vette át.

A munka végeztével:
![20200109_121944](https://user-images.githubusercontent.com/44705877/72077026-dbd90d00-32f6-11ea-9b29-da3e856e2df3.jpg)



A teljes fejlesztésre jellemző, hogy az egyes alkatrészeket, kódrészleteket külön-külön teszteltem és a főprogramba már csak az általam megfelelőnek ítélt megoldások kerülhettek be.

# A kód:
Python3 nyelven, a Thonny Python IDE környezetben. 
A fejlesztés során a forráskód 5 db külön fájlba került, ennek okait az egyes fájlok tárgylásánál részletezem.

### csengo.py
A törzsprogram, ez tartalmazza a legtöbb funkcionalitást és fogja össze a többi kódrészletet.

Az importált könyvtárak és hogy mire használtam őket, csoportosítva megtalálhatók a forráskódban.

Ezután a globális változókat inicializáltam.

A következő blokk a függvényeké, de ugorjunk inkább át rajtuk és térjünk vissza szépen megjelenésük, meghívásuk sorrendjében.

Először a pwFileHandle() függvény hívódik meg, ami ellenőrzi, hogy van-e már létrehozott fájl a jelszónak. Ha van, akkor azt használja, ha nincs, létrehoz egyet és beleírja az alapértelmezett jelszót.

```python
def pwFileHandle():
    
    global pwfile
    global password
    
    try:
        f = open(pwfile, "r")
        password = f.readline()
        f.close()
    #or create file with default password
    except:
        f = open(pwfile, "a")
        f.write(password)
        f.close()
```

Majd gui néven létrehoztam egy Tk ablakot, beállítottam a tulajdonságait és gombokat helyeztem el rajta.

```python
pwFileHandle()

gui = Tk()

gui.configure(background="light green")

gui.title("Csengo")

gui.geometry("530x250")
gui.attributes('-zoomed', True)

AwayButton = Button(gui, text = "Away", fg = "black", bg = "grey", command = Gone, font=('comicsans', 80), height = 1, width = 6)
AwayButton.place(x = 10, y = 20)
```

AwayButton megnyomására meghívódik a Gone függvény, ami egyszerűen az IsHome változót állítja 1-re és a gomb feliratát és színét is megváltoztatja. Piros háttéren Home szöveg. Itt a fejlesztésben a logikám az volt, hogy mindig azt mutassa a gomb ami a megnyomást követően aktív lesz. Ismételt megnyomásra visszaállít mindent az eredeti állapotára.

```python
#alternate between home and away
def Gone():
    
    global IsHome
    
    if (IsHome == 0):
        AwayButton.config(text = "Home" , bg = "red")
        IsHome = 1
    else:
        AwayButton.config(text = "Away", bg = "grey")
        IsHome = 0
```

DoorButton megnyomására meghívódik az OpenDoor függvény, ami elindítja az OpenDoor.py scriptet (erről később lesz szó), és meghívja a SaveToPicF() függvényt. Ez TakePic() függvény segítségével készít egy képet a kamerával, melynek neve az aktuális dátum/időpont, és ezt elmenti a megfelelő helyre, valamint beírja a nevet a picfile változóval hivatkozott szövegfájlba.

```python

#Open Door
def OpenDoor():
    SaveToPicF()
    os.system("python3 /home/pi/mems/MEMS/OpenDoor.py &")

#write a line to Pictures list file
def SaveToPicF():
    y = TakePic()
    f = open(picfile, "a")
    f.write("%s\n" % (y))
    #f.write("%s %d\n" % (y, origin))
    f.close()
    return y


#function that takes picture with current date and time as name
def TakePic():
    print("Taking pic")
    y = (time.strftime("%b-%d-%Y-%H-%M-%S"))
    x = "/home/pi/mems/" + y + ".jpg"
    camera.capture(x)
    return y
```

CallButton parancsa checkPrev(). Ha éppen nem volt aktív a "hívás" akkor a függvény létrehoz egy preview ablakot ami camera által látott képet mutatja, valamint elérhetővé teszi a külső fél számára a kommunikációt stream2.py elindításával (erről is egy kicsit később). Ha aktív volt a "hívás" akkor leállítja a preview ablakot, a változóknak visszaadja a kezdőértéküket és elküldi a KILL signalt stream2.py és stream3.py scripteknek.

SpeakButton parancsa Speak(), ami csak akkor csinál bármit is, ha aktív a "hívás". Ha igen akkor stream2.py és stream3.py között váltogat megnyomásonként, így lehet változtatni, hogy éppen melyik fél mikrofonja legyen aktív.

```python
#Start / Stop camera
def checkPrev():
    global prevcount
    global speakcount
    
    if (prevcount == 0):
        camera.start_preview(fullscreen=False, window=(500,50,480,480))
        prevcount=1
        
        #start program for voice communication
        os.system("python3 /home/pi/mems/MEMS/stream3.py &")
        
        
    else:
        camera.stop_preview()
        prevcount=0
        speakcount=0
        os.system("pkill -9 -f stream2.py")
        os.system("pkill -9 -f stream3.py")
        os.system("amixer -c 0 cset numid=3 1")

#change the direction of active voice communication
def Speak():

    global speakcount
    global prevcount
    if (prevcount == 1):
        if (speakcount == 0):
            os.system("pkill -9 -f stream3.py")
            os.system("python3 /home/pi/mems/MEMS/stream2.py &")
            speakcount=1
        else:
            os.system("pkill -9 -f stream2.py")
            os.system("python3 /home/pi/mems/MEMS/stream3.py &")
            speakcount=0
```

QuitButton parancsa Close(), ami megállít minden esetlegesen még futó folyamatot (preview, beszéd, és a perifériák érzékelése), visszaállítja az alapértelmezett hang outputot végül bezárja a gui ablakot.

SettingsButton és az ő általa hívott Options() függvénnyel eljutunk egy másik menübe/ablakba.
Az ablak létrehozása az előzőekben ismertetett módon történik.

```python
def Options():
    
    global newpwd
    
    settings = Tk()
    settings.configure(background = "blue")
    settings.title("Settings")
    settings.geometry("530x250")
    settings.attributes('-zoomed', True)
    
    equation = StringVar(settings, "New password") 

    expression_field = Entry(settings, textvariable = equation, font =('comicsans', 50), width = 13)
    expression_field.place(x = 700, y = 100)    


    ButtonBack = Button(settings, text = "Back", fg = "black", bg = "grey", font=('comicsans', 80), height = 1, width = 6, command = settings.destroy)
    ButtonBack.place(x=10, y=10)
    
    ButtonNID = Button(settings, text = "New ID", fg = "black", bg = "grey", font=('comicsans', 80), height = 1, width = 6, command = writeid)
    ButtonNID.place(x = 10, y = 200)
    
    ButtonData = Button(settings, text = "Data", fg = "black", bg = "grey", font=('comicsans', 80), height = 1, width = 6, command = ShowData)
    ButtonData.place(x = 10, y = 390)
    
    button1 = Button(settings, text=' 1 ', fg='black', bg='red', font=('comicsans', 50), command=lambda: press(1, equation), height=1, width=3) 
    button1.place(x=700, y=200)
```

ButtonBack bezárja az ablakot ezáltal visszatérünk az előző képernyőre.

ButtonNID writeid() függvénye meghívja idread() függvényt ami visszaadja a beszkennelt kártya számát string formátumban, amit aztán az rffile változó által hivatkozott fájlhoz hozzáír.

```python
#function reading card id
def idread():
    id, text = reader.read()
    strid = str(id)
    return strid

#save a new id to the database
def writeid():
    ID = idread()
    f = open(rffile, "a")
    f.write("%s\n" % (ID))
    f.close()
```

A számozott gombok segítségével adhatjuk meg az új jelszót a press() függvényen keresztül, ami hozzáírja a megnyomott gomb értékét az equation nevű változóhoz.
Az elfogadás az OK gomb, ezáltal OK() függvénnyel történik, ami az aktuális jelszót egyenlővé teszi a megadott kombinációval.
A CLS gomb és clear() függvény pedig törli equation és expression értékét, így újrakezdhető a bevitel.

```python
#for the password change in settings menu
def press(num, equation): 
     
    global expression
 
    expression = expression + str(num) 

    equation.set(expression)
    
# Function to clear the contents 
# of text entry box 
def clear(equation):
    global expression 
    expression = "" 
    equation.set("")
    
#save the change of password   
def OK(equation):
    
    global expression
    global password
    global pwfile
    password = expression
    
    f = open(pwfile, "w")
    f.write(password)
    f.close()
    
    clear(equation)
```

ButtonData showData() függvénye database.py scriptet indítja (erről is később).


A fő programrészre visszatérve a következő parancs - gui.after(10, poll) - 10 ms-onként meghívja poll() függvényt, amivel a matrix keypad bevitelei válnak érzékelhetővé és kezelhetővé.

```python
#loop to control peripherials
def poll():
    
    global pwd
    keys = keypad.pressed_keys

    if (str(keys) == "['A']"):
        DoorBell()
        time.sleep(0.3)
        
    elif (str(keys) == "['B']"):
        checkid()
        time.sleep(0.3)
        
    elif (str(keys) == "['*']"):
        pwd=""
        time.sleep(0.3)
        
    elif (str(keys) in numbers):
        pwd=pwd+(str(keys)[1])
        print(pwd)
        if (pwd == password):
            pwd=""
            OpenDoor()
        time.sleep(0.3)
            
        
    gui.after(10, poll)
```

A számgombok megnyomásával pwd értékét változtatjuk, az éppen megnyomott számot hozzáírjuk a változóhoz. Ha pwd éppen egyenlő password-dal akkor meghívódik OpenDoor() függvény, ami készít egy képet (a már ismert módon), majd elindítja OpenDoor.py scriptet (erről később).

```python
#Open Door
def OpenDoor():
    SaveToPicF()
    os.system("python3 /home/pi/mems/MEMS/OpenDoor.py &")
    

#Play sound and take picture
def DoorBell():
    global IsHome
    os.system("amixer -c 0 cset numid=3 1")
    y = SaveToPicF()
    os.system("aplay /home/pi/pythonok/match3.wav")
    
    if (IsHome == 1):
        SendEmail(y)
```


A * gomb törli pwd értékét.

A B gomb meghívja checkid() függvényt ami idread() függvény segítségével ellenőrzi, hogy a beszkennelt kártya száma szerepel-e az rffile változó által hivatkozott fájlban. Ha igen meghívódik OpenDoor(). Ha nem létezik ez a fájl nem történik semmi.

```python
#check if the read id is allowed to open the door
def checkid():
    ID = idread()
    
    try:
        f = open(rffile, "r")
        for x in f:
            x=x[:-1]
            if (x == ID):
                
                OpenDoor()
            
        f.close()
        
    except:
        k=1 #Basically: "Do nothing"
```

Az A gomb a csengetés gombja, meghívódik DoorBell() függvény. Ez készít egy képet (a már ismert módon) lejátsza a beállított hangfájlt (csengőszó), és ha IsHome értéke 1 (lásd AwayButton), meghívja SendEmail() függvényt. Ez a függvény e-mailt küld a beállított e-mail címre, csatolmányként az éppenkészült képpel.

Bármelyik gomb lenyomása után 0.3 másodpercet vár a program, hogy elkerülje a véletlen többszöri bevitelt.

A függvény végén megismételjük az after parancsot, hogy 10ms-enként meghívódjon.

A főrész utolsó érdemi parancsa a gui.mainloop() ezzel elkezdve a grafikus interfész ciklusát valamint az eseményvezérelt programszerkezetet.
Ha ebből kilépünk a Quit gombbal, már csak kiírja a program, hogy véget ért, egyértelmű jelzést adva, valamint felszabadítja a használt GPIO portokat (GPIO.cleanup)


### database.py

Ez a settings menüből elérhető ablak, ami a készült képek megjelenítésére alkalmas, azért került külön fájlba, mert túl sok megnyitott ablak egy programból bizonyos esetekben hibákhoz vezethetnek amikre nem találtam megoldást, és csak így működik.

Az importálások mindegyikét láttuk a korábbi fájlban, ezt nem részletezem.

A következő lépés a globális változók inicializálása.

Ezután következhet az ablak, a label és a gombok létrehozása és elhelyezése a már megismert módon.
A kép betöltéséhez az Antialias szűrőt használtam.

A Next és Prev gombok, valamint az általuk meghívott NextPic() és PrevPic() függvények lényegileg megegyeznek egymással és a programtörzs ide vonatkozó részével. Az egyetlen különbség a betöltött kép. NextPic() eggyel növeli, PrevPic() eggyel csökkenti counter értékét (amennyiben az valid), így változtatva, hogy picfile melyik sorában szereplő képet töltik be.

```python
#get line from file
name = linecache.getline(picfile, counter)
name = name [:-1]
path = "/home/pi/mems/"
fullname = path + name + ".jpg"

#load picture
img = ImageTk.PhotoImage(Image.open("%s" % (fullname)).resize((768, 480), Image.ANTIALIAS))
panel = tk.Label(database, image=img)
panel.pack(side="bottom", fill="both", expand="yes")
panel.place(x = 400, y= 80)

#Write the date = the name of the picture above it
date = StringVar(database, name)
datepanel = tk.Label(database, textvariable = date, font =('comicsans', 40))
datepanel.place(x = 500, y = 10)
```

### stream2.py és stream3.py
Egy sor kivételével megegyeznek, mindkettő lehetővé teszi, hogy az egyik oldalon elhelyezett mikrofonból a hang a másik oldalon elhelyezett output eszközön szólaljon meg.
Ezek azért kerültek külön fájlba, mert a raspberry nem képes egyszerre a jack és a hdmi kimeneten is hangot adni, valamint egy fájlban hibákhoz vezet, ha ugyan azt a csatornát akarom használni.

Először be kell állítani a használni kívánt audio outputot. Itt tér el a két fájl egymástól.
os.system("amixer -c 0 cset numid=3 2"), illetve os.system("amixer -c 0 cset numid=3 1")

Ezután létre kell hozni egy input és egy output streamet, majd egy végtelen ciklusban az input adatait az outputra rakja.
Azért használhattam végtelen ciklust, mert a főprogramból mindenképpen KILL signal-lal állítom le.

```python
#the code below is from the pyAudio library documentation
chunk=4096
RATE=44100

#change default audio output device to HDMI
os.system("amixer -c 0 cset numid=3 2")

p=pyaudio.PyAudio()

#input stream setup
stream=p.open(format = pyaudio.paInt16,rate=RATE,channels=1, input_device_index = 2, input=True, frames_per_buffer=chunk)

#output stream setup
player=p.open(format = pyaudio.paInt16,rate=RATE,channels=1, output=True, frames_per_buffer=chunk)
#player2=p2.open(format = pyaudio.paInt16,rate=RATE,channels=1, output=True, frames_per_buffer=chunk)

while True:            #Used to continuously stream audio
     data=np.fromstring(stream.read(chunk,exception_on_overflow = False),dtype=np.int16)
     player.write(data,chunk)
```

### OpenDoor.py
Arra való, hogy a zármechanizmust helyettesítő LED-et és az ajtó csukott állapotának érzékelését biztosítsa.
Azért került külön fájlba, mert csengo.py már használ egyfajta GPIO címzést, ami nem kompatibilis az általam ismert módszerek egyikével sem.

Először be állítom a LED-et vezérlő tüskét outputra, az ajtó csukását érzékelő pár egyik tagját inputra, a másikat outputra.
Miután a főprogramból kinyitották az ajtót (elindult ez a program) fel kell oldani a zárat, ezt jelképezi itt a piros LED felgyulladása.
10 másodperc van arra, hogy az ajtót kinyissuk, utána visszazár a zár. Ha a 10 másodperc leteltével az ajtó tárva van akkor nem zár be (ellehetetlenítve a becsukást), hanem addig ismételget egy ciklust, ami lényegében nem csinál semmit, amíg a becsukást érzékelő GPIO tüske LOW értéket kap (az ajtó csukásával zárul az áramkör így HIGH értéket kap).

Ezután kikapcsolja a LED-et és felszabadítja a használt GPIO portokat.

```python
import RPi.GPIO as GPIO

import time

GPIO.setmode(GPIO.BOARD)

#LED
GPIO.setup(12, GPIO.OUT)

#Contact testers
GPIO.setup(13, GPIO.OUT)
GPIO.setup(15, GPIO.IN, pull_up_down=GPIO.PUD_DOWN)

#turn on LED
GPIO.output(12, GPIO.HIGH)


time.sleep(10)
GPIO.output(13, GPIO.HIGH)

#Check for contact
while(GPIO.input(15) == GPIO.LOW):
    i=1

#turn off LED, and clean up
GPIO.output(12, GPIO.LOW)
GPIO.cleanup()
```

# Felhasznált források

* A tantárgy anyaga és előadásai
* https://pythonbasics.org/python-play-sound/
* https://www.tutorialspoint.com/python/tk_entry.htm
* https://classes.engineering.wustl.edu/ese205/core/index.php?title=Audio_Input_and_Output_from_USB_Microphone_%2B_Raspberry_Pi
* https://pimylifeup.com/raspberry-pi-rfid-rc522/
* https://learn.adafruit.com/matrix-keypad?view=all
* https://projects.raspberrypi.org/en/projects/getting-started-with-picamera/5
* https://docs.python.org/3/library/datetime.html
* https://realpython.com/python-send-email






