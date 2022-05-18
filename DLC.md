## 🔬 Analyseren 

Deze opdracht stond in het teken van server side optimization. dit betekent het optimaliseren van jouw pagina zodat deze sneller word. Hiervoor kan je verschillende optimizations uitvoeren. Ik ben allereerst gaan kijken naar de wat er voor nodig was om dit uit te gaan voeren. De 5 dingen die ik ga uitvoeren zijn:
- Minifying 
- Compression
- Caching
- Code splitting 
- Responsive images 

### Minifying

Het minifyen van bestanden betekent letterlijk het kleiner maken ervan. Door dit te doen maak je de CSS of JS bestanden kleiner wat weer bytes scheelt om in te laden. 

### Code splitting

Code splitting is het op splitsen van je Js code in verschillende kleinere bestanden en ze pas gebruiken wanneer ze nodig zijn. Ik heb voor deze sprint alleen niet hiervan gebruik gemaakt omdat ik geen client side javascript gebruik.

### Caching 

Caching is een methode om bestanden tijdelijk op te slaan, hierdoor bespaar je ook wat tijd aan het laden van de pagina.

### Compression

Ik heb compressie gebruikt om de downloadable hoeveelheid aan data dat word gegeven aan de gebruiker te verminderen.

### Responsive images

Images nemen een grote hoeveelheid aan data in. Om ervoor te zorgen dat de kwaliteit van de images optimaal blijven maar de grote van het bestand niet te groot word ben ik gaan kijken naar responsive images. Ik heb hiervoor gebruik gemaakt van image formats zoals .afiv .webp en .jpg. Afiv is een vrij nieuwe image compression die ervoor zorgt dat de kwaliteiten de details van de foto niet minder worden tijdens het compressie proces. 
Afiv word momenteel alleen maar op een paar browsers ondersteund. Daarom heb ik ook gebruik gemaakt van .webp en .jpg als fallback voor de afbeeldingen.

## ✏️ Ontwerpen


## ⚒️ Bouwen 

### Minifying
Ik ben begonnen door mijn css te gaan minifyen. Dit heb ik gedaan door het gebruik van Postcss, cssnano en autoprefix. De bestanden die zijn geminifyed zijn nu 1 regel met alle css die hiervoor gebruikt was. De bestanden (styles.css en header.css) zijn van 266b en 265b naar 10.3kb en 2.1kb gegaan. Dit scheelt al weer wat bites die ingeladen moeten worden.

### Caching 

Ik heb gebruikt gemaakt van caching. Ik heb het ingesteld op 1 dag omdat de projecten het enige is dat dynamisch word ingeladen. Dit word niet vaak gebruikt vandaar dat ik de caching op 1 dag heb gezet.

### Compression

### Responsive images 
Ik heb om de breakpoints te bepalen een breakpoint generator gebruikt. Die heeft voor mij de breakpoints bepaald van de afbeeldingen. Hierna heb ik gebruikt gemaakt van https://squoosh.app/. Met deze tool heb ik mijn afbeelding kleiner gemaakt maar tegelijk de kwaliteit van de afbeelding optimaal gehouden


<img width="708" alt="Schermafbeelding 2022-05-18 om 19 08 24" src="https://user-images.githubusercontent.com/90189750/169101570-c061e830-1d4c-41de-adda-a3087a4a40b6.png">

 
 

## 🖥️ Integreren 


## ✅ Testen  
