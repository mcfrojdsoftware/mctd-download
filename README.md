# McTD

Pokerklocka, high hand och bildspel på klubbens tv-apparater. Programmet körs på en vanlig Windows-dator, och varje tv visar en webbsida från den. Du styr allt från datorn eller mobilen.

**[Ladda ner McTD för Windows](https://github.com/mcfrojdsoftware/mctd-download/releases/latest/download/McTD-setup.exe)** (gratis)

Till tv:n, om du vill: **[Ladda ner McTD-tv för Raspberry Pi](https://github.com/mcfrojdsoftware/mctd-download/releases/latest/download/McTD-tv.img.xz)** (cirka 725 MB)

![Turneringsklockan på en tv](bilder/tv-klocka.jpg)

## Innehåll

- [Så hänger det ihop](#så-hänger-det-ihop)
- [Vad du behöver](#vad-du-behöver)
- [Installera McTD](#installera-mctd)
- [Anslut en tv](#anslut-en-tv)
- [Raspberry Pi som tv-enhet](#raspberry-pi-som-tv-enhet)
- [Styr från mobilen](#styr-från-mobilen)
- [Turneringsklocka](#turneringsklocka)
- [High hand](#high-hand)
- [Reklamskärmar](#reklamskärmar)
- [Inställningar](#inställningar)
- [Uppdatera](#uppdatera)
- [Om något krånglar](#om-något-krånglar)

## Så hänger det ihop

```mermaid
flowchart LR
  PC["Windows-dator med McTD"] --- R["Klubbens nätverk"]
  R --- TV1["Tv 1: turneringsklocka"]
  R --- TV2["Tv 2: reklam och high hand"]
  R --- M["Mobil: styr McTD"]
  PC -. "HDMI, valfritt" .- P["Tv eller projektor"]
  PC -. "ljud, valfritt" .- L["Förstärkare och högtalare"]
```

Datorn har koll på tiden och på vad varje tv ska visa. Tv-apparaterna behöver inget eget program, bara en webbläsare. Varje tv kan visa olika saker, och du byter innehåll från datorn eller mobilen.

McTD behöver inte internet för att fungera, bara ett nätverk som alla enheter är anslutna till.

## Vad du behöver

| Del | Krav |
|---|---|
| Dator | 64-bitars Windows 10 eller 11. Den ska vara på så länge något visas på tv-apparaterna. |
| Nätverk | Dator, tv och mobil på samma nätverk, med kabel eller wifi. Gästnätverk fungerar ofta inte, eftersom enheterna där inte når varandra. |
| Tv | En tv eller tv-låda med webbläsare, eller en tv som kopplas till datorn med HDMI. |
| Ljud, valfritt | Högtalare eller förstärkare kopplad till datorn. Allt ljud kommer från datorn, inte från tv-apparaterna. |
| Mobil, valfritt | Vilken nyare mobil eller surfplatta som helst. Ingen app behövs. |

### Vilken tv fungerar?

| Utrustning | Så gör du | Provat |
|---|---|---|
| Google TV Streamer | Installera den kostnadsfria webbläsaren TV Bro från Play Butik | Ja |
| Annan tv eller låda med Google TV eller Android TV | TV Bro | Nej, men bör fungera likadant |
| Amazon Fire TV | Webbläsaren Silk | Nej |
| Samsung eller LG med inbyggd webbläsare | Den inbyggda webbläsaren | Nej. Mycket gamla modeller kan sakna stöd. |
| Raspberry Pi 3 | [McTD-tv](#raspberry-pi-som-tv-enhet), som hittar datorn själv | Ja |
| Raspberry Pi 4, 5 eller Zero 2 W | [McTD-tv](#raspberry-pi-som-tv-enhet) | Nej. Zero 2 W har lite minne och kan vara för långsam. |
| Liten dator | En vanlig webbläsare i helskärm | Nej, men bör fungera |
| Tv eller projektor med HDMI till McTD-datorn | Använd [klockfönstret](#fönster-på-en-extra-skärm), ingen webbläsare behövs | Delvis |

Har du ingen smart tv är en billig tv-låda med Google TV i HDMI-uttaget den enklaste vägen.

## Installera McTD

1. Ladda ner [McTD-setup.exe](https://github.com/mcfrojdsoftware/mctd-download/releases/latest/download/McTD-setup.exe) och kör filen. Det kräver administratörsrättigheter på datorn.
2. Programmet är inte signerat, så Windows kan varna för en okänd utgivare. Välj **Mer information** och sedan **Kör ändå**.
3. Följ guiden och starta McTD.
4. Skriv klubbens namn under **Inställningar**.

Installationen öppnar datorns brandvägg för McTD, men bara för enheter på det egna nätverket.

**Tips:** låt datorn ha en fast adress i nätverket. Det ställs in i routern och kallas ofta DHCP-reservation. Annars kan adressen ändras, och då hittar tv-apparaterna inte datorn.

## Anslut en tv

1. Öppna **Kopplade enheter** i McTD. Där står adressen till datorn, till exempel `http://192.168.1.50`.

   ![Kopplade enheter](bilder/dator-enheter.jpg)

2. Öppna adressen i webbläsaren på tv:n. Skriv hela adressen med `http://` först. Tv:n visar en QR-kod och fyra siffror.

   ![Koden på tv:n](bilder/tv-koppla.jpg)

3. Koppla tv:n på ett av två sätt:
   - **Med mobilen:** skanna QR-koden med en mobil som redan [styr McTD](#styr-från-mobilen).
   - **Med datorn:** välj **Koppla tv** och skriv in de fyra siffrorna.
4. Ge skärmen ett namn, till exempel Långsidan, och välj vad den ska visa: ett bildspel, turneringsklockan, high hand eller en svart skärm.

Tv:n känns igen nästa gång den startas, så du behöver bara koppla den en gång. Du byter innehåll i listan bredvid skärmens namn.

### Inställningar för en skärm

Välj **Inställningar** bredvid skärmens namn för att byta namn på den, ta bort den eller ändra bilden. Klipper tv:n bort kanterna minskar du **Bildstorlek** tills allt syns.

![Inställningar för en skärm](bilder/dator-enhet.jpg)

**Bra att göra på tv:n**
- Spara adressen som bokmärke eller startsida, så slipper du skriva den igen.
- Stäng av skärmsläckaren och automatisk avstängning.

## Raspberry Pi som tv-enhet

Med McTD-tv blir en Raspberry Pi en färdig tv-enhet. Den startar direkt i helskärm och letar själv upp datorn, så du behöver inte skriva någon adress på tv:n.

**Förbered minneskortet**
1. Ladda ner [McTD-tv.img.xz](https://github.com/mcfrojdsoftware/mctd-download/releases/latest/download/McTD-tv.img.xz). Du behöver inte packa upp filen.
2. Öppna [Raspberry Pi Imager](https://www.raspberrypi.com/software/) och välj **Use custom** och filen. Välj ett minneskort på minst 8 GB. Allt på kortet raderas.
3. Hoppa över Imagers egna inställningar. De används inte.

**Starta**
1. Sätt i kortet och koppla in HDMI och ström. Första starten tar lite längre tid.
2. **Med nätverkskabel** behövs inget mer. **Utan kabel** visar tv:n efter en stund en QR-kod. Skanna den med mobilen och välj klubbens wifi på sidan som öppnas.
3. När enheten har hittat McTD visas den vanliga koden. [Koppla tv:n](#anslut-en-tv) som vanligt.

Enheten måste vara på samma nätverk som datorn.

Under **Kopplade enheter** och [**Inställningar**](#inställningar-för-en-skärm) ser du enhetens nätverk, adress, processor, minne och temperatur. Där kan du också byta upplösning, starta om enheten eller stänga av den. En avstängd enhet startas genom att dra ur strömmen och sätta i den igen.

**Uppdatera enheten**

Nya versioner av McTD-tv följer med när du uppdaterar McTD på datorn. Då står det "uppdatering finns" vid skärmen under **Kopplade enheter**.

1. Stoppa klockan om den går.
2. Välj **Inställningar** bredvid skärmens namn och sedan **Uppdatera**.
3. Vänta tills uppdateringen är klar, och dra inte ur strömmen. Tv:n tappar bilden en kort stund.

Enheten behöver inte internet. Fungerar inte den nya versionen går enheten tillbaka till den förra. Har minneskortet en äldre version än 0.1.17 behöver det skrivas om en gång först. Raspberry Pi OS och Chromium uppdateras inte på det här sättet, utan när du skriver om kortet.

**Bra att veta**
- Du kan skriva in wifi i förväg i filen `mctd.txt`, som syns på minneskortet i Windows.
- Bilden är 1920 × 1080 från början. Ser den utdragen ut väljer du en annan **Upplösning** under Inställningar.
- Är skärmen svart redan från start skriver du skärmens upplösning på raden `upplösning` i `mctd.txt`, till exempel `1280x1024`.
- McTD-tv bygger på [Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/) med programpaket från Debian och Raspberry Pi, bland annat Chromium. De har egna licenser, som finns i `/usr/share/doc` på kortet, och källkoden finns i Debians och Raspberry Pi:s paketarkiv.

### När skärmarna är på dygnet runt

- Pi:n behöver ingen daglig omstart. *Från version 1.1.0* startas bara webbläsaren om, en gång per natt mellan klockan 05 och 06 när turneringsklockan står still.
- Ge Pi:n egen ström, inte från tv:ns usb-port.
- Slår tv:n på sig själv när Pi:n startar? Stäng av HDMI-styrningen i tv:ns inställningar. Den heter ofta CEC, Anynet+, Simplink eller Bravia Sync.
- Slå på **Starta med Windows** under Inställningar i McTD, så att programmet öppnas igen när datorn har startat om och någon har loggat in.

## Styr från mobilen

<img src="bilder/mobil-klocka.jpg" width="300" alt="Klockan i mobilen">

1. Anslut mobilen till samma nätverk som datorn.
2. Välj **Inställningar**, **Mobiler som kan styra McTD** och **Koppla mobil** på datorn.
3. Skanna koden med mobilens kamera. Den gäller i tio minuter och för en mobil.

Mobilen har samma funktioner som datorn, utom att öppna fönster på datorn och installera uppdateringar. Flera mobiler kan styra samtidigt. Du tar bort en mobil under Inställningar.

## Turneringsklocka

### Välj eller skapa en turnering

![Lista med turneringsmallar](bilder/dator-valj-turnering.jpg)

Mallarna som följer med går att ändra, och du kan skapa egna. I en mall ställer du in:

- Inköp, klubbens rake i procent och startstack
- Speltyp: Texas No Limit, Pot Limit Omaha, en mix som växlar varje nivå, Sviten eller egen text
- Nivåer med mörkar, ante och minuter
- Pauser, och vilka marker som växlas bort i dem. Pauser längre än 15 minuter kallas matpaus.
- Om re-entry är tillåten och när sen registrering stänger

![Redigera nivåer](bilder/dator-nivaer.jpg)

Nivåerna går att ändra även när turneringen pågår.

### Under turneringen

![Turneringsklockan på datorn](bilder/dator-klocka.jpg)

- **Starta och stoppa** klockan, gå till förra eller nästa nivå, och lägg till eller ta bort en minut. Minst två spelare måste vara anmälda.
- **Räkna spelare** med − och +, och lägg till en re-entry med ett tryck.
- **Ångra senaste** om något blev fel.
- **Prispotten räknas ut** automatiskt och avrundas till jämna hundralappar. Antalet priser väljs automatiskt eller av dig, från ett till tio. Du kan också lägga till ett bubbelpris.

Tv:n visar tid, mörkar, nästa nivå, nästa paus, spelare kvar, prispott, priser, snittstack och hur länge sen registrering är öppen. Längst ner kan du ha en egen text.

### Lägen som syns på tv:n

**Växlingspaus.** Klockan väntar tills alla bord har växlat klart, och tv:n visar vilka marker som ska bort.

![Växlingspaus](bilder/tv-vaxling.jpg)

**Bubbelspel och i pengarna.** Klockan byter färg när nästa spelare blir utan pris och när alla som är kvar får pris. Vinnaren firas med konfetti.

![Bubbelspel](bilder/tv-bubbla.jpg)

### Begärd time

Om någon begär time trycker du på **Begär time**. Alla kopplade skärmar visar en nedräkning på 60 sekunder. På turneringsklockan ligger den på prisernas plats, så att klockan och mörkarna syns hela tiden. De sista tio sekunderna blir den röd och pulserar. Datorn plingar när nedräkningen startar och när tio sekunder är kvar. När tiden är ute försvinner den efter tre sekunder. **Avbryt time** tar bort den direkt. Turneringsklockan fortsätter som vanligt under tiden.

| 60 till 11 sekunder | Sista 10 sekunderna |
|---|---|
| ![Begärd time](bilder/tv-time.jpg) | ![Begärd time, sista sekunderna](bilder/tv-time-10.jpg) |

### Ljud

McTD har svenska röstmeddelanden, till exempel när mörkarna höjs, när en minut är kvar av nivån, vid paus och när bubblan spricker. De spelas på datorn. Du kan lyssna på dem och stänga av ljudet under Inställningar.

### Fönster på en extra skärm

Är en tv eller projektor kopplad till datorn med HDMI trycker du på **Öppna klockfönstret**. Dra fönstret till skärmen och dubbelklicka för helskärm. High hand har ett eget fönster, så att de kan visas på varsin skärm.

## High hand

![High hand på en tv](bilder/tv-highhand.jpg)

Skriv spelarens namn och välj de fem korten. Handen räknas ut automatiskt, men går att ändra. Tryck på **Spara ny högsta hand** så visas den på skärmarna. Antalet deltagare ändras direkt med − och +.

![Styrning av high hand](bilder/dator-highhand.jpg)

Före spel kan skärmen visa ett meddelande i stället för korten. Det döljs när första handen sparas och kommer tillbaka när du nollställer.

![Meddelande före spel](bilder/tv-highhand-meddelande.jpg)

Välj mellan två bakgrunder eller ladda upp en egen bild.

## Reklamskärmar

![Bildspel](bilder/dator-reklam.jpg)

Skapa ett eller flera bildspel med egna bilder och välj hur länge varje bild visas. Turneringsklockan och high hand kan vara med i samma bildspel. Klockan hoppas över när ingen turnering är vald.

Bilderna kan vara JPG, PNG, GIF eller WebP. Liggande bilder i formatet 16:9 fyller hela skärmen. Stora bilder som du laddar upp förminskas automatiskt.

**Bild från adress** hämtar en bild från en webbadress, till exempel `http://192.168.1.60/bilder/schema.jpg`. Datorn hämtar den på nytt var femte minut, så byts bilden ut på samma adress visas alltid den senaste. Svarar adressen inte visas den förra bilden. *Från version 1.1.0.*

## Inställningar

![Inställningar](bilder/dator-installningar.jpg)

- **Funktioner:** slå av turneringsklocka, high hand eller reklamskärmar om klubben inte använder dem. Minst en måste vara på.
- **Marker:** klubbens valörer, färger och egna bilder.
- **Klubbens namn** och **text längst ner** på klockan.
- **Varning för lokalens larm:** påminner på skärmarna och med ljud vid ett klockslag du väljer. Avstängd från början.
- **Ljud:** slå av och på, och lyssna på alla meddelanden.
- **Utseende:** mörkt eller ljust för varje enhet.
- **Starta med Windows:** öppnar McTD när någon loggar in på datorn. Avstängt från början. *Från version 1.1.0.*

## Uppdatera

McTD letar själv efter nya versioner när programmet startar och sedan två gånger om dygnet. Finns det en ny syns det i programmet. Öppna **Inställningar** på datorn och välj **Hämta och installera**. McTD stängs, uppdateras och öppnas igen, och tv-apparaterna ansluter av sig själva. Det går inte att uppdatera medan klockan går.

Har du en äldre version än 0.1.13 laddar du ner och kör den senaste installationsfilen. Turneringar, bilder och inställningar finns kvar i båda fallen.

## Om något krånglar

| Problem | Prova |
|---|---|
| Tv:n hittar inte sidan | Kontrollera att McTD är igång, att adressen börjar med `http://` och inte `https://`, och att tv:n är på samma nätverk som datorn, inte ett gästnätverk. |
| Tv:n hittade sidan förut men inte nu | Datorns adress kan ha ändrats. Jämför med adressen under Kopplade enheter. |
| Tv:n visar "Ingen kontakt med datorn" | McTD är stängt, datorn sover eller nätverket är nere. Tv:n ansluter själv när kontakten är tillbaka. |
| Klockan står still när McTD har startats om | Det är meningen. Kontrollera tiden och tryck på Starta klockan. |
| Raspberry Pi visar "Söker efter McTD" | Starta McTD på datorn och kontrollera att båda är på samma nätverk. Hjälper det inte, skriv datorns adress på raden `adress` i `mctd.txt` på minneskortet. |
| Inget ljud | Kontrollera vilken ljudutgång som är vald i Windows och att ljudet är på under Inställningar. |

## Dina uppgifter

Turneringar, bilder och inställningar sparas bara på din dator. McTD har inga konton. Programmet frågar GitHub om det finns en ny version. Inget om klubben skickas med.

## Fel och önskemål

Skriv under [Issues](https://github.com/mcfrojdsoftware/mctd-download/issues). Ange versionen, som står längst ner under Inställningar.

Programmet är gratis och lämnas utan garanti. Typsnittet Archivo används under SIL Open Font License. Namn och uppgifter i bilderna är påhittade.
