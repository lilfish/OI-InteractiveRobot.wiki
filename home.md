# Friendly robot concept
Ons idee is gebaseerd op het concept hieronder:


<img src="https://i.imgur.com/v7dhyw6.png" height="200">
<img src="https://i.imgur.com/ayex2fM.png" height="200">


In het concept zie je dat we willen werken met een bol bovenop de AGV. Hierin staat een projector om het gezicht te projecteren. De bol moet niet volledig doorzichtig zijn zodat het gezicht goed te zien is.
 
De reden dat we voor een bolvorm hebben gekozen is omdat we met de robot mensen willen aankijken. Op het moment dat je dit zou doen op een klein scherm zou het scherm moeten kunnen bewegen. We vermoeden dat als er bewegende delen in de robot zitten ze vast zullen lopen door stof. Dit denken we omdat de AGV robot rondrijdt in bijvoorbeeld een warenhuis.


# JavaScript

Voor het visualizeren van het gezicht wat geprojecteerd word aan de binnenkant van de koepel gebruiken we JavaScript. De twee JavaScript libraries gebruikt hiervoor zijn ThreeJS en TweenJS.

In ThreeJS hebben we een 3D bal gegenereerd en daarop het gezicht geanimeerd. Op deze manier verbuigt de 3D bal het beeld in een tegengestelde richting dan dat de koepel het zou verbuigen. Dit zorgt er voor dat het beeld recht blijft op de koepel.

Met gebruik van TweenJS zorgen we dat het animeren van de locatie van het gezicht soepel verloopt.

>  Voor meer informatie kijk naar het [ThreeJS gedeelte](ThreeJS gedeelte)

# Python

Voor de backend van het project gebruiken we Python. We hebben een eigen gecomplimeerde versie van Nvidia Facial recognition gemaakt. Deze detecteerd gezichten en emoties van mensen die voorbij lopen.

Om snelheid te behouden word het beeld in 4 stukken gedeelt om daarna de locatie van gezichten te berekenen. Het gezicht wat het dichtsbij staat word doorgegeven zodat de robot niet in de war raakt met naar wie hij moet kijken.

> Voor meer informatie kijk naar het [Python gedeelte](Python gedeelte)

# Gitlab structuur

In het project staan 5 folders. Deze folders zijn:
* Animations
* Code
* Examples
* Release
* Untested

De animatie folder bevat alle animaties los van het project

De code folder bevat alle code geschreven (en gebruikt) in het project

De examples folder bevat alle voorbeeld code en tests van het project

De release folder bevat de uiteindelijke code van het project samen met een startup file

De Untested folder bevat de code die nog eerst moet worden getest voordat hij naar Release kan worden verplaatst.

> Voor meer informatie over de werkomgeving ga naar de [Werkomgeving wiki](Werkomgeving)