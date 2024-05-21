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

## 🔵 21.05:
### Pleasurable carrousel + pagination


***


# 🦕 16 mei 2024:
## wingsan
### pleasurable menu: circular reveal menu transition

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

## tests

performance en accessibility test:

<img width="406" alt="Scherm­afbeelding 2024-05-16 om 23 45 45" src="https://github.com/Annevd/pleasurable-ui/assets/144009709/889d3ce4-d43c-4ac0-a105-8e819723ad8f">

keyboard test: tijdens de keyboard test kwam ik erachter dat hij niet door het menu gaat. Dit komt doordat ik de ```button``` voor het hamburger-menu had veranderd naar een ```label``` tag. Oplossing: tab-index toevoegen.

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

