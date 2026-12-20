# <%= @title %>

Opties in de {% prefspane Preview %}:

![Settings: Preview][1]

[1]: images/screenshots/preferences-Preview.jpg @2x width=714px height=1031px class=preferencepane-scroll

### Voorbeeldgedrag [preview-behavior]

Koppen samenvouwen secties
: Als u op een kopelement klikt, wordt het gedeelte tussen dit kopelement en de volgende kop samengevouwen.

Vereist ⌘-klik
: Als dit is aangevinkt, worden de koppen alleen samengevouwen/uitgevouwen wanneer erop wordt geklikt terwijl de Command-toets ingedrukt wordt gehouden.

Minikaartnavigatie inschakelen
: Genereer een visuele kaart van het document die verschijnt wanneer "0" wordt ingedrukt. Kan korte vertragingen veroorzaken bij het renderen van grote documenten.

Synchronisatievoorbeeld en bronscrollen
: Wanneer uw editor dit ondersteunt, laat u het voorbeeld scrollen zodat het overeenkomt met de overeenkomstige locatie in het brondocument.

Synchroniseer snelheidsmeting met scrollpositie
: Houd de overlay [Speed Reading](Speed_Reading.html) uitgelijnd met de schuifpositie van het voorbeeld. U kunt dit ook wijzigen via de overlay Snel lezen.

### Extra functies [additional-features]

Inhoudsopgave scrollpositie van tracks
: Inhoudsopgave markeert het huidige gedeelte.

Toon huidige koptekst bovenaan het voorbeeld
: Toont een kleine broodkruimelkop boven het voorbeeld. Wordt bijgewerkt terwijl u scrollt. Klik op een kop in het pad om ernaartoe te springen.

Display header link icons
: Toon bij aanwijzen een koppelingspictogram naast koppen. Klik om een Marked-deeplink naar die kop te kopiëren.

Markeringen tonen als de leesmodus uit staat
: Bewaarde leesmarkeringen ook buiten de leesmodus zichtbaar houden.

Markeringshandtekening
: Naam om geëxporteerde leesmarkeringen toe te schrijven.

Link-popovers inschakelen
: Een pop-upmenu weergeven wanneer op externe links wordt geklikt en vastgehouden voordat ze worden vrijgegeven.

Always open links in the background
: Open webkoppelingen in uw standaardbrowser zonder van Marked weg te schakelen. Command-klik opent de koppeling op de achtergrond.

Pop-upstatistieken voor tekstselectie
: Toon een pop-up voor het tellen van woorden voor de geselecteerde tekst wanneer er een selectie wordt gemaakt.

Valideer automatisch URL's bij update
: Valideer URL's bij het laden en vernieuwen van documenten. Geeft alleen resultaten weer als er fouten zijn.
: Dit voert [link validation](Link_Validation.html) uit elke keer dat het document wordt bijgewerkt (als u een aanzienlijk aantal links heeft, kan dit een langzaam proces zijn en moet dit worden vermeden).

### Scroll om te bewerken [scroll-to-edit]

Scroll om te bewerken
: Bij het bijwerken van het voorbeeld kan Marked het eerste punt bepalen waar het document is gewijzigd en er automatisch naartoe scrollen. Hierdoor blijft het voorbeeld gesynchroniseerd met uw huidige locatie in het document dat u aan het bewerken bent. De meest recente bewerkingsmarkering is het eerste verschil in het document sinds de laatste vernieuwing. Als u 'Omgekeerde diff-volgorde' inschakelt, wordt in plaats daarvan het laatste verschil in het document (van boven naar beneden) als de meest recente bewerking beschouwd.

Toon alle diff-markeringen
: Als dit is ingeschakeld, worden alle verschillen tussen de laatste vernieuwing en de huidige inhoud gemarkeerd in de rugmarge. U kunt door de bewerkingen navigeren en naar het midden van de weergave scrollen met behulp van <kbd>e</kbd> (vooruit) en {% kbd shift E %} (achteruit).

Meest recente bewerkingsmarkering weergeven
: Er verschijnt een kleine rode markering op het punt van de eerste gedetecteerde bewerking. Schakel dit uit om het onzichtbaar te maken. (Vereist **Toon alle diff-markeringen**.)

Omgekeerde diff-volgorde
: Als dit is ingeschakeld, worden verschillen in omgekeerde volgorde gemarkeerd (van onder naar boven). Dit heeft invloed op de navigatie, dus <kbd>e</kbd> zal omhoog navigeren, en {% kbd shift E %} zal naar beneden navigeren. De "meest recente bewerking" wordt het laatste verschil in het document.

«Scroll to edit» geldt voor de normale preview. Zolang [Deck](Deck.html) aan staat, is hetzelfde menu-item een aparte keuze voor het deck: standaard uit en bewaard met het document. Zie [Scroll naar Bewerken in a deck](Deck.html#deck-scroll-to-edit).

### Wiki-koppeling [wiki-linking]

Converteer [[Wiki-links]]
: Schakel de [wiki navigation](Wiki_Navigation.html) van Marked in voor `[[wiki link]]` syntaxis.

Standaardextensie
: De bestandsnaamextensie Marked wordt gebruikt bij het omzetten van wiki-links die geen extensie bevatten (bijvoorbeeld `md`).

### Deck [deck]

Standaard Deck-thema
: Het thema dat [Deck](Deck.html) gebruikt wanneer een document er zelf geen kiest. Standaard, League, Nacht, Solarized, Papier of Dracula.

Standaard Deck-weergave
: Of Deck standaard een lichte of donkere weergave gebruikt, of macOS volgt (Automatisch). De front matter van een document of je keuze in het Deck-menu heeft voorrang op deze instelling.

### Verschijning [appearance]

Donkere modus
: Geef alle vensters weer in de modus "Hoog contrast", met donker chroom en, indien beschikbaar, de omgekeerde versie van de huidige stijl (mogelijk niet van toepassing op Custom stijlen).

Match systeeminstelling
: Automatisch overschakelen naar de donkere modus wanneer de donkere modus van macOS voor het hele systeem wordt in- of uitgeschakeld.

Toon het volledige pad in de venstertitel
: Indien ingeschakeld, zal Marked het volledige pad naar het huidige document in de venstertitel weergeven.
