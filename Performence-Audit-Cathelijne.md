https://pagespeed.web.dev/analysis/https-www-kruidvat-nl/lyxyxncncn?form_factor=desktop 

Ik doe deze audit over www.kruidvat.nl.  

## Largest Contentful Paint (LCP) 

Largest Contentful Paint houdt in hoelang het duurt vanaf wanneer de pagina begint met laden totdat het grootste plaatje of textblock op het scherm komt.  

Kruidvat zit hier in het oranje gebied met een 3.3.

De score kan verbeterd worden door:
* Ongebruikte JavaScript weg te halen
* Als er font-display in css wordt gebruikt zodat de text zichtbaar wordt terwijl de pagina inlaad

## Cumulative Layout Shift (CLS) 

De Cumulative layout shift gaat over hoeveel de elementen op je pagina onverwacht verspringen. 

De score van kruidvat zit hier in slecht.

De score kan verbeterd worden door:
* Als afbeeldingen een hoogte en breedte hebben dan is de kans dat ze verspringen kleiner

## First Contentful Paint (FCP) 

First Contentful Paint houdt in hoelang het duurt vanaf dat de pagina begint met laden totdat er iets op de pagina tevoorschijn komt. 

De score van kruidvat zit hier in het rode gebied.
 
De score kan verbetert worden door:
* Als er font-display in css wordt gebruikt zodat de text zichtbaar wordt terwijl de pagina inlaad

## Speed Index (SI) 

Speed index houdt in hoelang het duurt om alle visuele elementen van een pagina om in te laden.

De speed index zit in het rode gebied.
De speed index kan verbetert worden door de hele site sneller te maken.

## Total Blocking Time (TBT) 

De Total Blocking Time houdt in de totale aantal tijd dat een site niet reageerd op user input.

De score van kruidvat zit hier in het groene gedeelte.

De total blocking time kan verbetert worden door:
* De DOM proberen kleiner te maken bijvoorbeeld door onnodige HTML weg te halen
* Door JavaScript te optimizen zal er minder tijd zijn waar bezoekers niet met de pagina kunnen interacten

## Algemene verbeterpunten

* Als de afbeeldingen in een WebP of een AVIF worden gezet in plaats van een PNG ef een JPEG, dan zijn ze compacter en dan laden ze sneller.
* Als de afbeeldingen een hoogte en breedte hebben dan is er minder data nodig waardoor ze sneller laden.
* Door de cache data langer te houden kun je mensen die de site herhalelijk bezoeken sneller maken

