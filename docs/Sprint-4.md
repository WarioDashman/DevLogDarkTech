## Sprint 4

Deze laatste sprint was vooral drukte, waarbij ik niet had verwacht dat ik alles op tijd af zou hebben, maar met hulp van de Heere en mijn team, heb ik me er door heen geduwd en kan ik zeggen dat ik mijn deel eindelijk af heb kunnen maken. Wat was mijn deel: De code voor de knop en het bijwerken van de behuizing van mijn knop. In deze laatste devlog leg ik uit wat er in die tussentijd is gebeurd. 

### DE KNOP

De vorige sprint was er een plan opgezet om de functionaliteit van de knop werkend te maken. Het begin was er al, maar het was nog niet klaar, dus werd dat verschoven naar de volgende sprint. Dat is me uiteindelijk gelukt. En dit is hoe het is gegaan:

1. **Het knopnummer vastgesteld.** Ik heb de encoder aangesloten en met de tijdelijke `<PixelButton />`-tester gecontroleerd welke knop werd ingedrukt. Dat bleek knop **0** te zijn.
2. **De gamepadhook aangepast.** In `useGamepad.ts` heb ik aparte callbacks gemaakt voor indrukken en loslaten. De hook controleert alleen knop 0 en vindt de eerste aangesloten gamepad, ook als er lege plekken in de lijst zitten. Bij loslaten, loskoppelen, focusverlies of het verbergen van de pagina wordt het loslaat event ook verwerkt.
3. **Een snelle tik onderscheiden van ingedrukt houden.** In `useBooth.ts` heb ik `toggleTalking` vervangen door functies om praten te starten en te stoppen. De hook houdt zelf bij of de knop is ingedrukt. Na 150 milliseconden begint de opname; laat je eerder los, dan wordt het startcommando geannuleerd. Bij loslaten na de start wordt de opname gestopt.
4. **De functies aangesloten op de gamepad.** In `conversation-flow.tsx` starten en stoppen stabiele callbacks het praten. Indrukken wordt alleen verwerkt als chatten mogelijk is en de robot niet nadenkt. Loslaten wordt altijd doorgegeven, zodat de opname ook stopt als de backend nog niet heeft gemeld dat hij luistert.
5. **Een knop op het scherm toegevoegd.** Die gebruikt dezelfde start- en stopfuncties als de gamepad. Aanraken en vasthouden start het praten; loslaten, annuleren of de knop verlaten stopt het. Ook heb ik de instructieteksten aangepast en voorkomen dat lang indrukken op een touchscreen tekst selecteert of een contextmenu opent.

<img width="400" alt="Description of the picture" src="images/Schermafbeelding 2026-12-16 233410.png" />
<img width="400" alt="Description of the picture" src="images/Schermafbeelding 2026-12-16 233447.png" />
<img width="400" alt="Description of the picture" src="images/Schermafbeelding 2026-12-16 233611.png" />

Nadat ik mijn teamgenoot heb doorgegeven dat mijn code klaar was, gaf ik aan mijn teamgenoot door dat ik klaar was, zodat hij het kon checken en mergen met de dev branch. Met een kleine aanpassing na, was alles werkende, dat op de stappenplan staat beschreven.

#### Wat ging goed?

Het proces van het maken van de code en hetgeen wat ik ervan heb geleerd, sinds het een tijdje geleden is, sinds ik laatst heb geprogrammeerd. Dus ik vond het fijn, dat ik even weer iets kon doen wat ik leuk vindt, zonder problemen op te merken dat het niet werkte.

#### Wat kon beter? 

Automatisch te werk gaan met de code, zonder echt te weten, wat het precies doet. Zelf weet ik nu wel hoe de code werkt, maarik weet bijvoorbeeld niet zo goed, wat `useEffect` precies doet, waardoor ik soms de oplossing wel uitvoer, maar niet echt erachter komt, wat het precies doet.

### DE BEHUIZING

De vorige keer dat ik erover sprak was de nieuwe behuizing uitgeprint maar was het veel te klein en moesten er aanpassingen gedaan worden om het passend te maken voor de fysieke knop. IK had al de design gemaakt van de vorige sprint, maar deze keer, zorg ik ervoor dat het zo ruim genoeg is, dat de knop erin gaat passen

1. meet de werkelijk afmetingen van de knop zelf: diameter knop, grootte van de onderkant en de lengte van de build zelf
2. In fusion, klik op een van de vlakken van de body, vervolgens op press/pull en pas op die manier de grootte van de behuizing aan.

<img width="450" alt="Description of the picture" src="images/Schermafbeelding 2026-12-15 225105.png" />

3. Klik dan op create >> cylinder, selecteer de oppervlak, dan kies je de plek, waar je de gat wil hebben en sleep met je muis tot de grootte dat je wilt hebben.

<img width="450" alt="Description of the picture" src="images/Schermafbeelding 2026-12-16 110613.png" />

<img width="450" alt="Description of the picture" src="images/Schermafbeelding 2026-12-16 114023.png" />

<img width="450" alt="Description of the picture" src="images/Schermafbeelding 2026-12-16 114045.png" />


4. wanneer dat is gedaan klik je de dropdown menu waar join staat, en selecteer "Cut" om zo de gat groter te maken.

Wanneer het gat groter is gemaakt heb ik de opening waar de USB connector in gaat vergroot, om zo makkelijker erbij te komen, wanneer we klaar zijn met onze build. DE stappen zijn ongeveer hetzelfde als met de opening, maar het moeilijkste hiervan is dat ik vaak te maken had met limieten, waardoor ik het niet met gemak naar voren kon schuiven. Ook heb ik de hoogte van de opening aangepast, om op die manier de andere opening met gemak te bereiken.

Helaas was ook deze aanpassing nog niet genoeg. de opening was nog steeds te klein, waardoor het niet erin past. Wel was de zijopening breed genoeg, waardoor de usb connector er wel in past, dus dat ik wel een plus punt.

Deze week ga ik nog mijn laatste design aanpassingen toepassen en uitprinten, zodat tijdens de expositie de knop er wel in past.

#### Wat ging goed?

IK heb me eerst goed laten voorbereiden en zelfonderzoek laten doen zonder het internet te gebruiken, omdat mede hierdoor ik ervoor zorg dat ik de juiste keuzes maak, voordat ik iets ga 3d printen. Voordat ik de afmeting ging aanpassen, heb ik eerst zelf afmetingen gedaan om erachter te komen hoe groot de afmetingen moeten zijn. zo weet ik precies wat er aangepast moest worden en hoe groot de aanpassing moest zijn.

#### Wat kan beter?

Ik wenste dat ik eerst om advies vroeg om erachter te komen of de knop wel gaat passen of niet, voordat ik naar de printer verzend. Nu mmoet ik namelijk weer naar het lab gaan om de design weer uit te printen, waarvan ik dus niet weet of het wel gaat passen of niet. Zo kon ik geld besparen en weet ik zeker dat ik maar een keer hoeft te gaan en niet meerdere malen.

### Conclusie

Er gebeurde niet superveel tijdens de sprint, maar dit was ook de sprint waarbij de focus lag op het werkende krijgen van wat er al was en het misschien nog verbeteren wanneer er nog tijd was. En eindelijk heb ik het voor elkaar gekregen om iets te realiseren. Dat is me zeker ook gelukt en daar kan ik daadwerkelijk trots op zijn. Voor de gehele semester zelf, was het een halfjaar van vele up's en downs, van kappotte computer en het snel vinden van een vervanger tot het bedenken van ideeën en de ontwerp ervan en later toch nog iets gaan coderen en realiseren. Ik hoop dat deze sprint en semester een nieuwe inkijk heeft gegeven, niet alleen over hoe duister technologie kan zijn in onze maatschappij,  maar ook mezelf kan vinden, hoe nou wel en niet te werk ga, om zo chaos te voorkomen en orde te stellen in mijn werkwijze en werkhouding voor de komende 2 schooljaren.  
