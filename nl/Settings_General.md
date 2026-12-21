# <%= @title %>

Opties in de {% prefspane General %}:

![Settings: General][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Statusbalk [status-bar]

Stijlkiezer tonen
: Toont de stijlkiezer in de onderste balk van het voorbeeldvenster.

Toon het aantal woorden
: Toon het aantal woorden (en de knop Statistieken) in de onderste balk van het voorbeeldvenster.

Toon in plaats daarvan het aantal tekens
: De teller in de statusbalk toont tekens in plaats van woorden. Deze optie is beschikbaar wanneer **Toon het aantal woorden** aan staat.

Het aantal woorden is exclusief
: Berekeningen van het aantal woorden kunnen elke combinatie negeren van:

- **Voetnoten/Citaties**
- **Blokcitaten**
- **Ingesprongen codeblokken** (afgeschermde codeblokken zijn altijd uitgesloten)
- **Onderschriften van afbeeldingen**

### Snelkoppelingen [shortcuts]

Klik op het sneltoetsveld om een sneltoetscombinatie op te nemen die een gebeurtenis activeert:

Activeer Marked
: Schakel over naar Marked wanneer deze sneltoets in een willekeurige toepassing wordt ingedrukt.

Eerste raam omhoog
: Breng het voorste (laatst actieve) Marked voorbeeldvenster naar de voorgrond zonder de huidige applicatie te verlaten.

Actiepalet openen
: Open het [Quick Actions](Quick_Actions.html) commandopalet terwijl Marked actief is. Deze sneltoets is van toepassing op {% appmenu File, Quick Actions… %} en werkt alleen binnen Marked (niet vanuit andere applicaties).

Waarschuwingen opnieuw instellen
: Herstel alle waarschuwingsdialogen die u eerder hebt gesloten, zodat ze opnieuw kunnen verschijnen.

### Raam [window]

Herstel geopende documenten bij het starten van Marked
: Indien ingeschakeld, opent Marked de documenten die open waren toen u de laatste keer stopte. Schakel dit uit om zonder vensters te starten. Deze instelling is Marked-specifiek en onafhankelijk van de Dock-optie **Sluit vensters wanneer u een toepassing afsluit**.

Breng de focus terug naar de vorige app
: Indien ingeschakeld, als een actie verhogen/brengen-op-update ervoor zorgt dat Marked de focus op de voorgrond overneemt, wordt de toetsenbordfocus teruggezet naar de app die zich vóór de update het meest bevond (zoals uw teksteditor). Indien uitgeschakeld, voert Marked deze focusoverdracht nooit uit. Als Marked niet vooraan staat, heeft deze optie geen effect.

Breng het bijgewerkte document naar voren
: Wanneer een voorbeeld wordt bijgewerkt, selecteert u het tabblad ervan of plaatst u het venster op de voorgrond **alleen binnen Marked**. Als een andere applicatie op de voorgrond staat (bijvoorbeeld uw teksteditor), blijft Marked op de achtergrond. Het juiste tabblad is geselecteerd, zodat het klaar is als u terugkeert naar Marked. Om het voorbeeld boven alle applicaties weer te geven zonder Marked te activeren, gebruikt u in plaats daarvan **Verhoog venster bij update**.

Verhoog venster bij update
: Wanneer er een wijziging wordt gedetecteerd in een bewaakt bestand, zal het voorbeeldvenster voor dat document boven andere vensters op uw bureaublad verschijnen zonder Marked te activeren.

Doorschijnend op de achtergrond
: Vervaag het venster als het niet scherpgesteld is. Gebruik de schuifregelaar **Window opacity** om de dekking in te stellen.

Schakel geheugenintensieve functies op grote documenten uit
: Schakel enkele processorintensieve functies uit, zoals inklapbare koppen wanneer documenten groter zijn dan 100k.

Nieuwe documenten openen in
: Kies **Separate windows**, **Follow system** (de macOS-instelling voor tabbladen) of **Tab in current window**. Wanneer u tabbladen gebruikt, navigeert u met {% kbd cmd shift [/] %} en [Quick Open panel](Quick_Open.html).

Gebruik ⌘1–⌘9 om stijlen te kiezen
: Standaard aangevinkt, zodat {% kbd cmd 1 %} tot en met {% kbd cmd 9 %} stijlen selecteren. Haal het vinkje weg om in plaats daarvan {% kbd cmd 1 %} tot en met {% kbd cmd 8 %} te gebruiken om naar dat tabblad te gaan (en {% kbd cmd 9 %} voor het laatste tabblad). Stijlsneltoetsen beginnen dan bij {% kbd opt cmd 1 %}. Zie [Using ⌘1–⌘9 for Tabs](Style_Manager.html#cmd-number-tabs).

Bestanden geopend vanuit de Finder
: Kies wat er gebeurt wanneer u één Markdown-bestand opent vanuit de Finder, het Dock of Open met. **“Nieuwe documenten openen in” volgen** (de standaard) opent het in een nieuw venster of tabblad, zoals hierboven. **Voorste document vervangen** wisselt het bestand in het voorste Marked-venster, zodat het bekijken van veel bestanden vanuit de Finder geen stapel vensters of tabbladen oplevert. De vervanging verschijnt nog steeds in het menu Geschiedenis, en u kunt terugstappen met {% kbd cmd [ %}. Meerdere bestanden tegelijk openen, een bestand openen dat al open is, en bestanden openen vanuit Marked (zoals met [Quick Open](Quick_Open.html)) gedragen zich zoals gewoonlijk. Zie ook [Browsing a folder of files](Document_Navigation.html#browsing-a-folder-of-files).
