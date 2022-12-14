# Mijn proces


**User story:** 

Als bewoner van Amsterdam-Oost wil ik duidelijk kunnen inzien, waar ik stekjes op een fysieke locatie kan ophalen, brengen of ruilen.

***

## Analyseren
Tijdens deze fase ben ik gaan analyseren wat ik kan verbeteren aan mijn website. Doormiddel feedback te vragen weet ik waar mijn aandacht punten liggen.

**Feedback van van vorige Sprint Review:**

* Nooit je site beginnen met "Welkom".
* Kleur van de lettertype is niet zo zichtbaar.
* Bij het uploaden van een foto, moet er wel rekening gehouden worden dat het wel een foto van een plant moet zijn.
* Achtergrond van h2 nog een extra background color geven, voor het geval de background-image niet zichtbaar is.

**Feedback van Larissa Klaasen:**

* Border van de tab moet meer zichtbaar zijn.
* Overzicht pagina één list maken in plaats van twee, hier door loopt de flow beter.
* De focus op de H1 word soms overgeslagen. Test tot het wel vloeiend loopt. 


## Ontwerpen

Mijn overzicht pagina heb ik opgebouwd doormiddel van een grid, maar om het wat makkelijker te maken voor mijn responsive-design, kreeg ik het advies om gebruik te maken van display (flex).

Hier onder een schets hoe ik dat ga doen:

![image](https://user-images.githubusercontent.com/112856590/199231557-c9502550-1ad2-4caf-aed3-33450f69f696.png)

## Bouwen

Feedback wat ik heb ontvangen van Larissa Klaasen ben ik gaan verwerken zoals hier onder te zien is heb ik mijn overzicht niet meer in twee listen maar één list van gemaakt dit zorgt voor minder verwarring voor de screen reader. 

![image](https://user-images.githubusercontent.com/112856590/207293153-28ad57e6-f7c2-4671-9c68-296e78c6cd35.png)

Vervolgens heb ik in me CSS bij de (ul) een display: (flex) toegepast zoals hier onder te zien.

![image](https://user-images.githubusercontent.com/112856590/207294199-81078175-88dd-48c5-b599-d001f4691920.png)

Verder had ik nog feedback wat ik ook heb toegepast 
* Nooit je site beginnen met "Welkom". 

-- Dit heb ik weg gehaald --

* Kleur van de lettertype is niet zo zichtbaar. 

-- kleur heb ik donkerder gemaakt van het lettertype --

* Bij het uploaden van een foto, moet er wel rekening gehouden worden dat het wel een foto van een plant moet zijn.

-- hier heb ik nog geen oplossing voor --

* Achtergrond van h2 nog een extra background color geven, voor het geval de background-image niet zichtbaar is.

-- Hier heb ik bij elke background image een passende background color gegeven. --

## Integreren 

De website staat op Github en heeft een live url: http://plantswap.jalal.student.fdnd.nl/

## Testen

Ik ben begonnen met de toegankelijkheid test van een Lighthouse Audit.

**1. Lighthouse Audit**

Lighthouse is een geautomatiseerde test die ik in mijn Chrome browser heb uitgevoerd. In de Devtools heb ik de Lighthouse kunnen gebruiken.
Dit was een groot succes aangezien ik een score van 100% heb behaald. 

![image](https://user-images.githubusercontent.com/112856590/207297497-e46ae733-b978-4bd3-8e8f-d86e6d7e9ec7.png)


**2. Handmatige test**

**Keyboard-navigatie Test**

Ik ben gaan navigeren met de (Tab) knop door de website en dit ging zeer goed.

**Screenreader Test**

Ik maakte gebruik van de VoiceOver optie om zo mijn screenreader te testen. Wat mij opviel is dat de informatiestroom wel logisch was, dat zat wel goed.

**Interactive elements Test**

Interactieve elementen, zoals links en knoppen, moeten te onderscheiden zijn van niet-interactieve elementen. Het is moeilijk voor gebruikers om door een site of app te navigeren als ze niet kunnen zien of een element klikbaar is. Hier heb ik zelf geen rekening mee hoeven houden, aangezien ik geen "niet-interactieve elementen" gebruik in mijn website. 


