# Anne
## 🟡 15.05:
### Pleasurable menu 

Vandaag ben ik begonnen met het maken van mijn eerder geschetste ontwerp. Het plan was om een quick menu op de hover te maken, en het volledige menu op de click, maar na overleggen met een docent heb ik besloten het quick menu gewoon als menu te maken met een click. Het wordt anders namelijk verwarrend voor de gebruiker, omdat in beide menus precies hetzelfde zouden staan, en dat dus dubbelop zou zijn. Daarnaast geeft dit quick menu een soort 'app' uitstraling wat goed bij Tumi Muno past. Aan de hand van [dit voorbeeld](https://codepen.io/Annevd/pen/ExzjMwQ) heb ik een beginnetje gemaakt.

Ik heb het nu nog in de code staan als een hover maar ga dit later nog omzetten naar een click met Javascript.

**Dit is hoe het er tot nu toe uitziet:**

![image](https://github.com/Annevd/pleasurable-ui/assets/144004647/00d00979-f66e-4569-8380-cde221daaac1)

## 🟢 16.05:
### Pleasurable menu 2

Vandaag ben ik verder gegaan aan het nieuwe menu.
Als eerst heb ik de knoppen om het menu te openen en te sluiten omgezet naar 1 knop die beide acties afhandeld. In plaats van een `svg`  heb ik nu 3 `<span>`'s gebruikt om deze te animeren naar een kruisje. Op deze manier heb ik minder html en een leuke animatie. Dit heb ik gemaakt aan de hand van [dit](https://codepen.io/shooft/pen/oNdeLXQ) voorbeeld.

Voor de interactie van dit nieuwe menu staat de `nav` standaard rechtsonder gepositioneerd met `position: fixed;`. De `<ul>` staat ook vast met `position: fixed;` zodat als het menu geopend wordt, de list items vanuit dat punt verschijnen. 

De list items hebben standaard `opacity: 0;` zodat ze niet te zien zijn als het menu dicht is.

**Voorbeeld code:**
```CSS
.menu-open { 
  ul {
      display: block;
      position: relative;
  }
  
   ul li {
    opacity: 1;
  }
  
  ul li:first-child {
    top: -4.5rem;
    left: 2rem;
  }
``` 

Met Javascript voeg ik de class `menu-open` toe aan de nav, dit zet elk individueel list item op de goede plek met `position: fixed;` en animeert het hamburger menu naar een kruisje.

In de html staat de `open-menu` class er standaard op voor het geval dat Javascript het niet doet. Als Javascript wel aanstaat, dan wordt deze class van de nav weggehaald, en pas weer toegevoegd zodra er op de menuknop gelikt wordt.

**Dit ziet er in de code zo uit:**
```JS
document.addEventListener("DOMContentLoaded", function () {

  nav.classList.remove('menu-open')
``` 

**Zo ziet mijn nieuwe _pleasurable menu_ eruit:**

![TuMiMundo-GoogleChrome2024-05-1614-11-00-Trim-ezgif com-video-to-gif-converter](https://github.com/Annevd/pleasurable-ui/assets/144004647/5a24201a-4fde-4acf-a1e5-7e919caae921)

### Testen

Het menu is volledig tab-baar en heeft de passende aria-labels. Ook scoort het 100% met de lighthouse test!

![image](https://github.com/Annevd/pleasurable-ui/assets/144004647/623102aa-6ab4-4d9a-a240-835f79156316)

### Bronnen
- [Theory of User Delight](https://www.nngroup.com/articles/theory-user-delight/)
- [Frontend performance checklist](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/)
- [A designers huide to documenting accessibilty](https://stephaniewalter.design/blog/a-designers-guide-to-documenting-accessibility-user-interactions/)

## 🔵 21.05:
### Pleasurable carrousel: Progressive Enhancement

Voor de deeltaak PE van deze sprint maar óók voor de leertaak heb ik gewerkt aan de pleasurable laag van mijn carrousel.
**Dit waren de voorgaande 3 lagen:**
- **Laag 1 (functional):** HTML
- **Laag 2 (reliable):** Scroll-snap met CSS zodat je zonder Javascript ook door de carrousel heen kan
- **Laag 3 (usable):** Carrousel is bestuurbaar aan de hand van de knoppen met Javascript

Voor de pleasurable laag (_**laag 4**_) heb ik een werkende paginatie gemaakt met een animatie. Óok kan je de carrousel nu besturen met de pijtljes op je toetsenbord, voor extra toegankelijk. Tot slot, als de carrousel niet verder naar links of naar rechts kan, wordt de animatie niet afgespeeld.

1. **Bestuurbare carrousel met pijltjes:**

Om ervoor te zorgen dat de carroussel ook bestuurbaar is met de pijltjes op je toetsenbord, heb ik gebruik gemaakt van 2 extra `eventListeners` met de `event keys` `arrowLeft` en `arrowRight`. Daarin zit dezelfde functionaliteit van de carrousel als in het `click` event. 

Om te checken of het om `arrowLeft` of `arrowRight` gaat, heb ik gebruik gemaakt van een `switch` statement.  Dit is een manier om een variabele te vergelijken met verschillende waarden en op basis daarvan verschillende blokken code uit te voeren. Het is een alternatief voor meerdere `if...else if...else` statements.

**Code met uitleg:**
```JS
document.addEventListener("keydown", function (event) {
      switch(event.key) {
          case 'ArrowLeft': //Als het pijltje naar links wordt ingedrukt, voer dan onderstaande code uit
              if (carrousel.scrollLeft > 0) { //Als er nog content links is buiten je view, voer dan onderstaande code uit
                  carrousel.scrollBy({ //Voorgaande carrousel logica
                      left: -storyWidth.offsetWidth,
                      behavior: "smooth",
                  });
              }
              break;
          case 'ArrowRight': //Als het pijltje naar rechts wordt ingedrukt, voer dan onderstaande code uit
              if (carrousel.scrollLeft + carrousel.clientWidth < carrousel.scrollWidth) { //Als de huidige horizontale scrollpositie van de carrousel (carrousel.scrollLeft) plus de zichtbare breedte van de carousel (carrousel.clientWidth) kleiner is dan de totale breedte van alle inhoud binnen de carousel (carrousel.scrollWidth),
//voer dan onderstaande code uit
                  carrousel.scrollBy({ //Voorgaande carrousel logica
                      left: storyWidth.offsetWidth,
                      behavior: "smooth",
                  });
              }
              break;
      }
  });
```
- **Notes:** Deze conditie, `if (carrousel.scrollLeft + carrousel.clientWidth < carrousel.scrollWidth)` zorgt ervoor dat de carrousel alleen naar rechts kan scrollen als er nog content aanwezig is om te laten zien. Zo ja, dan scrollt de carrousel naar rechts.

2. **Paginatie animatie:**

Om deze animatie te maken heb ik ten eerste de HTML veranderd van de paginatie. De knoppen zijn hetzelfde, alleen de paginanummers zijn veranderd naar bolletjes. Ik heb gekeken naar [dit](https://codepen.io/MarioD/pen/OmWaqz?editors=1010) voorbeeld.

- **HTML:**

```HTML
<div class="pagination-container"> <!-- container voor de bolletjes -->
    <div class="little-dot  little-dot-first"></div> <!-- eerste kleine bolletje -->
        <div class="little-dot">
             <div class="big-dot-container"> <!-- container voor het grote bolletje-->
                 <div class="big-dot"></div> <!-- het grote bolletje -->
             </div>
        </div>
    <div class="little-dot  little-dot-last"></div> <!--laatste kleine bolletje -->
</div>
```

- **CSS:**

De `div`s krijgen gewoon styling met basic CSS om het eruit te laten zien als bolletjes.

Om ervoor te zorgen dat de bolletjes op hun plek blijven voor, na en tijdens de animatie maak ik een class aan die de container van de paginatie `18px`/`-18px` naar rechts of links verplaatst.
```CSS
.transition-prev .pagination-container { /* Hetzelfde doe ik voor next */
    animation: pagination-container-prev 0.3s forwards;
  }

@keyframes pagination-container-prev {
  0% { transform: translateX(0); }
  100% { transform: translateX(18px); }
}
```
Ook voor élk bolletje en elke kant (links/rechts) maak ik een class aan die deze naar voor of terug gaan animeren. Dus voor `little-dot-first` heb ik 2 classes, namelijk `.transition-prev` en `.transition-next` waarbij ook weer 2 keyframes horen: `slideLeft` en `slideRight`. Hetzelfde voor `little-dot-last`.

```CSS
  .transition-prev .little-dot-first { /*Dezelfde logica voor next */
    animation: slideLeft 0.4s 0.3s forwards cubic-bezier(0.165, 0.84, 0.44, 1);
  }

@keyframes slideLeft { /* Dezelfde logica voor right maar dan natuurlijk +18px */
  0% {
    transform: translateX(0px);
  }

  100% {
    transform: translateX(-18px);
  }
}
```
Voor het middelste grote bolletje maak ik ook weer een class aan die het bolletje naar links/rechts zal verplaatsen.

```CSS
  .transition-next .big-dot { /* In dit geval gaat het naar rechts */
    right: auto;
    left: -6px;
  }
```
Ook heeft de big-dot container transities zodat het bolletje wel in het midden blijft staan voor, na en tijdens de animatie.

```CSS
.transition-next .big-dot-container {
    right: auto;
    left: 3px;
  }

  .transition-prev .big-dot-container {
    animation: big-dot-container-prev 0.3s forwards;
  }
  
  .transition-next .big-dot-container {
    animation: big-dot-container-next 0.3s forwards;
  }

@keyframes big-dot-container-prev {
  0% { transform: translateY(-50%); }
  100% { transform: translateY(-50%) rotate(-179deg); }
}

@keyframes big-dot-container-next {
  0% { transform: translateY(-50%); }
  100% { transform: translateY(-50%) rotate(-181deg); }
}
```
- **JS:**

Voor de Javascript om de classes voor de animatie toe te voegen, schrijf ik de logica onder alle `eventListeners`. 

**Bijvoorbeeld:**
```JS
nextButton.addEventListener("click", function () {
      if (carrousel.scrollLeft + carrousel.clientWidth < carrousel.scrollWidth) {
          carrousel.scrollBy({
              left: storyWidth.offsetWidth,
              behavior: "smooth",
          });
          paginationWrapper.classList.add('transition-next'); //Voegt de class van de animaties toe
          setTimeout(cleanClasses, 500); //Haalt de animatie classes weg nadat deze zijn afgerond
      }
  });

function cleanClasses() { //Functie om de animatie class weg te halen
    paginationWrapper.classList.remove('transition-prev');
    paginationWrapper.classList.remove('transition-next');
}
```

**Dit is het eindresultaat:**

![TuMiMundo-GoogleChrome2024-05-2112-36-27-Trim-ezgif com-resize](https://github.com/Annevd/pleasurable-ui/assets/144004647/16c23268-3db3-48c2-8f56-813416e7fd24)

### Testen

Ik heb deze versie getest op Chrome en Firefox en het werkt zoals het zou moeten. Je kan swipen en klikken op de knoppen om door de carrousel heen te gaan. Ook kan je nu de pijltjes knoppen op je toetsen bord gebruiken en heeft de paginatie een leuke animatie.

**Lighthouse test:**

![image](https://github.com/Annevd/pleasurable-ui/assets/144004647/9328dc94-6f57-459e-9769-51e310124f4d)

### Bronnen
- [Theory of User Delight](https://www.nngroup.com/articles/theory-user-delight/)
- [Frontend performance checklist](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/)
- [A designers huide to documenting accessibilty](https://stephaniewalter.design/blog/a-designers-guide-to-documenting-accessibility-user-interactions/)

## 🟣 22.05
### Pleasurable like interactie

Vandaag ben ik begonnen met het ontwerpen en maken van een pleasurable like interactie. Mijn [oorspronkelijke idee](https://github.com/Annevd/pleasurable-ui/wiki/2.-Ontwerpen#schets-pleasurable-like-interaction) was helaas te ingewikkeld en heb nu besloten een tweede idee te bouwen. Wanneer je een playlist liked, valt er boven het menu een hartje in het menu, als melding dat de playlist succesvol is geliked en ook op een andere pagina in het menu te vinden is.

Ik heb al een begin gemaakt aan de code maar is nog niet ver genoeg om uitgebreid te documenteren. Ook heb ik geprobeerd een custom viewtransition te maken alleen is dit vandaag nog niet gelukt. Ik kom hier morgen op terug! :)

## ⚫ 23.05:
### Pleasurable like interactie: Progressive Enhancement

Voor de deeltaak PE van deze sprint maar óók voor de leertaak heb ik gewerkt aan de pleasurable laag van de like interactie. Dit waren de voorgaande 3 lagen:

1. **Laag 1 (functional):** HTML + werkend met server.js
2. **Laag 2 (reliable):** CSS
3. **Laag 3 (usable):** View transition + geen refresh met client-side fetch

Voor de laatste laag (_**laag 4**_) ben ik bezig met custom view transitions en een pleasurable like interactie, waar je een melding krijg in je menu dat er een playlist geliked is met een animatie met GSAP. Dit is zodat de gebruiker weet dat zijn gelikede playlists ook onder hen profiel terug te vinden zijn. (Deze staan hier nu nog niet maar in de toekomst zouden ze daar wel kunnen komen te staan.)

**Ik ben begonnen met de HTML om het hartje in het menuknopje te zetten:**
```HTML
<button class="menu-button home hamburger">
    <svg class="heart" width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Heart svg -->
    </svg>

    <svg viewBox="0 0 100 80" width="40" height="40" class="hamburger">
        <!-- Hamburger svg -->
    </svg>
</button>
```
**Vervolgens heb ik het hartje absoluut gepositioneerd met CSS:**
```CSS
.heart {
  position: absolute;
  right: -0.2rem;
  bottom: 2.5rem;
  pointer-events: none; /* Zodat je er niet op kan klikken */
  z-index: 101;
}
```
**Daarna heb ik met GSAP het hartje zo geanimeerd dat het in het menu valt:**
```JS
const tlAlert = gsap.timeline({ paused: true });

 tlAlert
  .from(heart, { // Het hartje gaat vanaf...
    duration:.6,
    opacity:0,
  })
  .from(heart, { // Het hartje gaat vanaf...
    duration:.8,
    y:"-8em",
    scale:3,
    ease: "power2.in",
  }, "<") // Het hartje animeert naar de originele positie die ik eerder met CSS heb aangegeven
  .to(menuBtn, { // Het knopje animeert naar...
    duration:.1,
    y:"0.3em",
  }, "-=.2")
  .to(menuBtn, { // Het knopje animeert naar...
    duration:1.5,
    y:"0em",
    ease: "elastic.out(1,0.3)",
  });
});
```
**Tot slot geef ik in de client-side fetch aan om de animatie te starten en de melding te weergeven zodra er een playlist geliked wordt:**
```JS
 forms.forEach(function (form) {
    form.addEventListener("submit", function (event) {
      loader.classList.add("show");

      let data = new FormData(this);
      data.append("enhanced", true);

      const playlistItem = this.closest(".playlist"); // Om het eerste element met die class te vinden die het submit event getriggered heeft
      const isLikeAction = playlistItem.classList.contains("unliked"); // Om te checken of het playlist de class "unliked" bevat, 
// zodat de animatie alleen gebeurd als er een playlist geliked wordt, en niet ge-unliked

      fetch(this.action, {
        method: this.method,
        body: new URLSearchParams(data),
      })
        .then(function (response) {
          return response.text();
        })
        .then(function (responseHTML) {
          if (document.startViewTransition) {
            document.startViewTransition(function () {
              document.querySelector(".liked-playlists > div").innerHTML = responseHTML;
            });
          } else {
            document.querySelector(".liked-playlists > div").innerHTML = responseHTML;
          }

          loader.classList.remove("show");

          if (isLikeAction) { // Als een playlist die nog nietgeliked is het submit event getriggered heeft...
            playlistItem.classList.remove("unliked"); // Haal dan de class "unliked" weg, omdat deze nu wél geliked is
          } else {
            playlistItem.classList.add("unliked"); // Voeg anders de class weer toe
          }
        });

      if (isLikeAction) { // Als een playlist die nog nietgeliked is het submit event getriggered heeft...
        tlAlert.restart(); // Speel dan de animatie af
        heartAlert.classList.add("heart-alert") // En voeg de melding toe aan het profiel
      }

      event.preventDefault();
    });
  });
```

**Dit is hoe dat er nu uit ziet:**

![TuMiMundo-GoogleChrome2024-05-2311-22-22-Trim-ezgif com-video-to-gif-converter](https://github.com/Annevd/pleasurable-ui/assets/144004647/4b602810-1ddd-4c21-a96a-5210ffaa4690)

### Testen

Ik heb deze versie getest op Chrome en Firefox en het werkt zoals het zou moeten. 

**Dit was het resultaat van de lighthouse test:**

![image](https://github.com/Annevd/pleasurable-ui/assets/144004647/a478cbae-36db-4b6e-94f5-34af5c345ed5)

De toegankelijkheid heb ik naar 100 gebracht door een passend `aria-label` toe te voegen.

### Bronnen
- [Theory of User Delight](https://www.nngroup.com/articles/theory-user-delight/)
- [Frontend performance checklist](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/)
- [A designers huide to documenting accessibilty](https://stephaniewalter.design/blog/a-designers-guide-to-documenting-accessibility-user-interactions/)
- [Disney principles](https://dribbble.com/stories/2020/07/27/disney-principles-of-animation-ui-interactions)
- [Choosing the right easing](https://web.dev/articles/choosing-the-right-easing)
- [GSAP](https://gsap.com/)
- [View transitions](https://developer.mozilla.org/en-US/docs/Web/CSS/::view-transition)

***

# wingsan
## 🦕 16 mei 2024:
### pleasurable menu: circular reveal menu transition

Het huidige menu is een dropdown menu. Dit vond ik een beetje hard overkomen en daarom ben ik gaan kijken naar andere transities voor het menu. Ik heb besloten om een circular reveal menu te maken, omdat dit wat zachter oogt. De circulaire transitie is vloeiender dan de dropdown en is dus meer visually pleasing.

Om een soort van circular reveal menu te maken heb ik eerst de code voor huidige dropdown menu weggehaald. Vervolgens heb ik het volgende toegevoegd voor de circular reveal effect.

Als eerst heb ik van de buttons een toggle gemaakt voor het openen en sluiten van het menu. Hiervoor heb ik ```<button>``` veranderd naar ```<label>```. Omdat het ```for``` attribute niet werkt/bedoeld is voor de ```button``` tag.

``` ejs
<input type="checkbox" id="active">

<label for="active" title="open menu" class="menu-button home">
    <svg width="32" height="32" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
        <path ............../>
    </svg>
</label>
```

In css geef ik de property ```clip-path``` mee aan de nav. Met ```clip-path``` zorg ik ervoor dat het menu voor een deel zichtbaar is maar voor een deel ook verborgen is. Deze zichtbare knip/cut staat op dezelfde positie als de menu-button. Verder geef ik alvast een transitie mee voor een smooth animatie.

``` css
nav {
  clip-path: circle(0rem at calc(100% - 3rem) calc(100% - 3rem));
  transition: clip-path 0.5s ease-in-out;
``` 

Vervolgens zorg ik dat het menu wordt open getoggeld wanneer er op de button wordt geklikt, oftewel wanneer de checkbox actief is. De radius van de knip/cut van het menu vergroot met 75%.

``` css
#active:checked ~ nav {
  clip-path: circle(75%);
}
```

![tm_circularrevealmenu](https://github.com/Annevd/pleasurable-ui/assets/144009709/2a716b5e-72f5-4377-a1cd-436ff5f2e068)

### tests

performance en accessibility test:

<img width="406" alt="Scherm­afbeelding 2024-05-16 om 23 45 45" src="https://github.com/Annevd/pleasurable-ui/assets/144009709/889d3ce4-d43c-4ac0-a105-8e819723ad8f">

keyboard test: tijdens de keyboard test kwam ik erachter dat hij niet door het menu gaat. Dit komt doordat ik de ```button``` voor het hamburger-menu had veranderd naar een ```label``` tag. Oplossing: tab-index toevoegen.



## 🐢 22 mei 2024
### pleasurable carrousel: pagination with GSAP

De huidige carrousel bestaat uit 3 lagen: een core html laag voor de functionaliteit, een extra css laag voor de styling (huisstijl en scroll + scroll-snap functie), en nog een laag voor het sliden door de carrousel met previous en next buttons.

Momenteel bestaat de carrousel uit 3 kolommen. Ik wilde de huidige previous en next buttons uit de carrousel veranderen naar 3 knoppen voor de paginering, waarmee je met elke button naar de desbetreffende kolom/pagina binnen de carrousel kan navigeren. Dit heb ik pleasurable gemaakt door er een selector aan toe te voegen met een elastisch effect wanneer je over de buttons hovered, dit maakt het allemaal wat speelser. Dit vond ik goed passen bij TuMi Mundo, omdat het een app is voor kinderen.

Eerst heb ik in html een lijst met knoppen aangemaakt, ook heb ik een lijst gemaakt voor styling van de knoppen.

```ejs
<div class="pagination">
    <ul class="circles"> /* lijst met cirkels */
        <li class="select"></li> /* dit dient als visuele selector */
        <li class="circle"></li> /* cirkel ter styling van de buttons */
        <li class="circle"></li>
        <li class="circle"></li>
    </ul>
    <ul class="pages"> /* lijst met knoppen voor de navigatie */
        <li class="page-number"><button>1</button></li>
        <li class="page-number"><button>2</button></li>
        <li class="page-number"><button>3</button></li>
    </ul>
</div>
```

Vervolgens heb ik in css gezorgd voor de styling van de paginering.

<img width="257" alt="image" src="https://github.com/Annevd/pleasurable-ui/assets/144009709/09148aa3-e9b2-40df-8469-31a752a7e4d7">

Met position relative op de parent-element en position absolute op child-elementen heb ik er voor gezorgd dat de bovenstaande .cirkels op dezelfde plaats komt te staan als de buttons. Met z-index zorg ik ervoor dat de buttons boven op de .circles uitkomen.

```ejs
.pagination {
    position: relative;
    display: flex;
    justify-content: center;
} 

 .pagination .circles {
    position: absolute;
    z-index: 1;
    background-color: transparent;
  }

.pagination .pages {
    position: relative;
    z-index: 2;
  }

```

<img width="157" alt="image" src="https://github.com/Annevd/pleasurable-ui/assets/144009709/3faea2e3-1f2f-4308-902d-a2c599741aa3">

Met javascript zorg ik er vervolgens voor dat de buttons geselecteerd kunnen worden wanneer er op gehovered wordt. Dit doe ik eerst door elementen te selecteren die nodig zijn. 

```javascript
 const buttons = document.querySelectorAll(".pagination button"); // alle buttons selecteren
 const select = document.querySelector(".pagination .select"); // de selector selecteren
```

Vervolgens voeg ik een Eventlistener toe aan de buttons op hover voor het oproepen van de animatie bij hoveren.

``` javascript
buttons.forEach((button, index) => {
  button.addEventListener("mouseenter", function(e) {
    animateSelect(e);
  });
```

De button moeten als volgt geanimeerd worden wanneer er wordt gehovered.

``` javascript
function animateSelect(e) {
     const target = e.currentTarget; // variabele voor waar de muis zich op het moment bevind
     gsap.to(select, { // verplaatsen van de selector naar de button waar de muis zich op dat moment bevindt
         duration: 2, // verplaatsing duurt 2 seconden
         x: target.offsetLeft - 37, // voor de positie van de selector
         ease: Elastic.easeOut.config(0.8, 0.5) // voor het elastisch bewegen van de selector over de x-as
     });
 }
```

## 🐙 23 mei 2024 
### navigeren door de stories/carrousel

Voor het navigeren naar de juiste kolom/pagina wanneer er op een van de paginering buttons wordt geklikt, selecteer ik weer de elementen. Ook heb ik een extra variabele aangemaakt die meet wat de totale breedte is van een kolom.

``` javascript
const storiesContent = document.querySelector(".stories-content"); // de stories selecteren
```

Ik voeg weer een evenlistener toe aan de buttons die de scrollToColumn functie aanroept wanneer er op een button wordt geklikt.

``` javascript
button.addEventListener("click", function() {
    scrollToColumn(index);
  });
});
```

Daarna definieer ik hoe de scrollToColumn functie eruit moet zien:

```javascript
function scrollToColumn(index) {
  const scrollPosition = columnWidth * index; // berekent de horizontale positie waar naar heen moet worden gescrolled: de breedte van een kolom x de index van de desbetreffende button waarop geklikt wordt.
  gsap.to(storiesContent, { // animeren van de stories met gsap.
    duration: 0.5,
    scrollLeft: scrollPosition,  // scrollen naar de boven beschreven scrollpositie.
    ease: 'power1.inOut' // ease in en out animatie van de scroll
  });
}
```

![pleasurable carrousel GSAP](https://github.com/Annevd/pleasurable-ui/assets/144009709/3d17f555-c3d9-4322-921a-1101cba87261)



## 🐡 27 mei 2024 
### toegankelijkheid + performance test

accessibility + performance test via lighthouse: hieruit kwam een goede score (zie afbeelding).

<img width="157" alt="image" src="https://github.com/Annevd/pleasurable-ui/assets/144009709/63ad364d-f942-4140-8d59-bb9e3ddb9e38">


keyboard test: tijdens het tabben door de website, miste de focus op de paginering.

Ik heb dit aangepast in javascript.

hiermee zorg ik ervoor dat de selector ook wordt geanimeerd wanneer er op wordt gefocused.
``` javascript
button.addEventListener("focus", function(e) {
      animateSelect(e);
  });
```

en hiermee zorg ik voor scrollen naar de juiste kolom wanneer er op een button wordt gedrukt met de keyboard.
```
  button.addEventListener("keydown", function(e) {
      if (e.key === "Enter" || e.key === " ") {
          e.preventDefault();
          scrollToColumn(index);
      }
  });
 });
```

## gebruikte bronnen

https://www.nngroup.com/articles/theory-user-delight/

https://dribbble.com/stories/2020/07/27/disney-principles-of-animation-ui-interactions

https://gsap.com
***



# Lisa

## 🌸 16.05

### icon 🍔

veeel te veel tijd aan het besteden aan het icoon van het menu, en het animeren van de svg.

```html
    <svg viewBox="0 0 100 80" width="40" height="40" class="hamburger">
            <rect class="rect-one" width="90" height="14" rx="8" fill="#fff"></rect>
            <rect class="rect-two" y="30" width="90" height="14" rx="8" fill="#fff"></rect>
            <rect class="rect-three" y="60" width="90" height="14" rx="8" fill="#fff"></rect>
    </svg>
```

```css
.cross-one {
  transform: rotate(-45deg);
  translate: 5px -20px;
}

.cross-two {
  transform: rotate(45deg);
  translate: 35px -55px;
}

.fade-rect {
  opacity: 0;
  translate: -200px;
}
```

resultaat: 

![ezgif com-crop](https://github.com/Annevd/pleasurable-ui/assets/131701505/8a8fdec6-3c34-4834-aeee-eba46c7b8df2)


### menu 

ik heb [deze bron](https://medium.com/@maketechstuff/how-to-close-sidebar-menu-when-click-outside-it-3fff95ba2c22) gebruikt om ervoor te zorgen dat het menu ook dicht klapt wanneer je op een andere plek in het scherm klikt.

```js
// close menu when clicked outside of it
document.onclick = function(e){
    if (!menuBtn.contains(e.target) && !nav.contains(e.target) ) {
        nav.classList.remove("show");
        menuBtn.classList.remove("move-btn");
        menuBtn.classList.remove("cross")
    }
}
```
de huidige versie:

![ezgif com-crop](https://github.com/Annevd/pleasurable-ui/assets/131701505/032a131e-6039-42dd-ae81-f6d0e3ded40c)

Ik heb een media query gebruikt zodat het op een groot scherm vanaf de zijkant komt. Als het dan nog boven stond werden de list items te breed, en zag het er niet meer goed uit.

Ik wil nog wel iets meer doen met de hovers of animaties, misschien nog een soort backdrop toevoegen zodat de rest van het scherm erachter wat meer wegvalt wanneer het menu open geklapt is. Ook wil ik de icoontjes nog aanpassen, ik vind die van de lessons, stories en playlists te vergelijkbaar en daardoor verwarrend.

### Testen

voor de zekerheid even een lighthouse test gedaan, en het is 100% accessible! Het menu is ook tab-baar.

<img width="533" alt="Scherm­afbeelding 2024-05-16 om 16 00 16" src="https://github.com/Annevd/pleasurable-ui/assets/131701505/80746b8f-85de-4470-a2f7-e428f94472ef">

## 17.05
### hamburger icon animation (op de gemergde testbranch)

We hebben Wing's menu gekozen om mee verder te gaan, en een paar kleine aanpassingen te maken hieraan. Zo ga ik zorgen dat het icoontje geanimeerd word wanneer je het menu opent of sluit.

Ik heb eerst de checkbox en label vervangen voor een button, en mijn svg hier aan toegevoegd. Daarna heb ik de css en js toegevoegd.

De animatie werkt nu wel als je er op klikt, maar het menu komt niet meer tevoorschijn.


#### fixed it B)

ik had de clip-path niet juist verplaatst. 

![Schermopname2024-05-17om21 00 52-ezgif com-video-to-gif-converter](https://github.com/Annevd/pleasurable-ui/assets/131701505/778a7bd8-16e9-4ac0-9642-a3bd29091500)

### 22.05
## Pleasurable Like

Ik wil met een svg een animatie maken, maar geeen idee waar ik moet beginnen. Uiteindelijk [dit voorbeeld](https://codepen.io/team/keyframers/pen/poJjQbj?editors=1100) gevonden wat heel erg lijkt op wat ik wil doen. Ik ga hier verder mee aan de slag.

### 23.05
## start

begin van de button styling.

<img width="55" alt="Scherm­afbeelding 2024-05-23 om 12 42 11" src="https://github.com/Annevd/pleasurable-ui/assets/131701505/b88a1345-01d8-4557-8fb7-0afa894c70cb">

animatie bij :active 
```css
.like-button:active {
  animation: depress 0.5s var(--easing) both;

}

@keyframes depress {
  from, to {
    transform: none;
  }
  50% {
    transform: translateY(5%) scale(0.9);
  }
}
```

## frustratie 😔

wat ik wilde lukte niet, kon niet vinden hoe ik verder moest, dus even mee gestopt en wat anders gaan doen omdat ik anders mn laptop uit het raam ging gooien

## button :hover ✨

verder gegaan met de buttons ✨pleasurable✨ maken met hover en active states.

![Schermopname2024-05-23om15 06 03-ezgif com-video-to-gif-converter](https://github.com/Annevd/pleasurable-ui/assets/131701505/0f399469-06fe-41bd-b9b5-799731dd6960)

ik heb `filter: saturate(2)` gebruikt om de kleur aan te passen, zonder voor elk menu item een andere kleur te moeten mee geven. 

Na dit gifje heb ik de animatie iets aan gepast zodat ie wat minder heftig is, de rotatie is minder groot  en langzamer.

#### :focus-visible

Ik heb een focus state gegeven, zodat als er tab gebruikt word, het ook duidelijk is welk element is geselecteerd. nu krijgt het een rode border mee.

```css
.menu a:focus-visible {
  scale: 1.01;
  border: 5px solid var(--like);
}
```

## home page
### 27.05

Ben begonnen met de soort van interactie die ik wil hebben op de homepage, namelijk dat de ogen van de muis svg mijn cursor volgen. Hiervoor heb ik [deze codepen](https://codepen.io/GabEsu/pen/VdKjPE?editors=1010) gevonden. 

Ik heb geprobeerd die code toe te passen, maar kreeg het niet werkend. Ik heb chatgpt gebruikt om het op een andere manier toe te passen, waarbij ik wat meer uitgebreide JS kreeg. Dit werkte ook niet echt lekker. 

Hierna bedacht ik om te proberen om het apart toe te passen op de ogen, in plaats van op allebei tegelijk. Dit werkte wel! Het was een beetje spelen met de wiskund er achter, maar heb het nu precies goed gekregen!

```js
// Add an event listener to track mouse movement
document.addEventListener('mousemove', (event) => {
  // Get the current cursor position
  const cursorX = event.clientX;
  const cursorY = event.clientY;

  // Select the elements representing the right eye area and right pupil
  const rightEye = document.querySelector('.right-eye-area');
  const rightPupil = document.querySelector('.right-pupil');
  
  // Select the elements representing the left eye area and left pupil
  const leftEye = document.querySelector('.left-eye-area');
  const leftPupil = document.querySelector('.left-pupil');
  
  // Move the right pupil according to the cursor position
  moveRightEye(rightEye, rightPupil, cursorX, cursorY);
  
  // Move the left pupil according to the cursor position
  moveLeftEye(leftEye, leftPupil, cursorX, cursorY);
});

// Function to move the right pupil
function moveRightEye(rightEye, rightPupil, cursorX, cursorY) {
  // Get the bounding rectangle of the right eye area
  const rightEyeRect = rightEye.getBoundingClientRect();
  // Calculate the center coordinates of the right eye area
  const rightEyeCenterX = rightEyeRect.left + rightEyeRect.width / 2;
  const rightEyeCenterY = rightEyeRect.top + rightEyeRect.height / 2;

  // Calculate the difference between the cursor position and the eye center
  const rightDeltaX = cursorX - rightEyeCenterX;
  const rightDeltaY = cursorY - rightEyeCenterY;
  // Calculate the distance between the cursor and the eye center
  const rightDistance = Math.sqrt(rightDeltaX * rightDeltaX + rightDeltaY * rightDeltaY);

  // Limit the pupil movement to within the eyeball
  const rightMaxMovement = rightEyeRect.width / 8; // Maximum movement within the eye area (adjust as necessary)
  const rightLimitedDistance = Math.min(rightDistance, rightMaxMovement);
  // Calculate the angle between the cursor and the eye center
  const rightAngle = Math.atan2(rightDeltaY, rightDeltaX);
  // Calculate the new position for the right pupil
  const rightPupilX = rightLimitedDistance * Math.cos(rightAngle);
  const rightPupilY = rightLimitedDistance * Math.sin(rightAngle);

  // Move the right pupil to the new position
  rightPupil.style.transform = `translate(${rightPupilX}px, ${rightPupilY}px)`;
}
```

### testen 

de performance en accessibility zijn beide goed. Kwam er hier wel achter dat de menu button niet accessible is, want die had geen arialabel. deze heb ik toegevoegd.
```<button aria-label="open menu" class="menu-button home hamburger">```

### preview

![ScreenRecording2024-05-28at18 58 31-ezgif com-video-to-gif-converter](https://github.com/Annevd/pleasurable-ui/assets/131701505/f07b8c03-93a6-4db3-9f78-3d86c144a583)


## homepage - text bubble

Ik was begonnen met een text bubble toevoegen op de homepage met een svg. [Koop](https://codepen.io/KoopReynders/pen/xyReLB?editors=1100) heeft me hier iets veel makkelijkers voor gestuurd: clip path! met behulp van [deze bron](http://bennettfeely.com/clippy) .

```css
clip-path: polygon(0% 0%, 100% 0%, 100% 80%, 57% 80%, 45% 100%, 31% 80%, 0 80%);
```