# Anne

## Pleasurable menu 

### 🟡 15.05:

Vandaag ben ik begonnen met het maken van mijn eerder geschetste ontwerp. Het plan was om een quick menu op de hover te maken, en het volledige menu op de click, maar na overleggen met een docent heb ik besloten het quick menu gewoon als menu te maken met een click. Het wordt anders namelijk verwarrend voor de gebruiker, omdat in beide menus precies hetzelfde zouden staan, en dat dus dubbelop zou zijn. Daarnaast geeft dit quick menu een soort 'app' uitstraling wat goed bij Tumi Muno past.

Ik heb het nu nog in de code staan als een hover maar ga dit later nog omzetten naar een click met Javascript.

**Dit is hoe het er tot nu toe uitziet:**

![image](https://github.com/Annevd/pleasurable-ui/assets/144004647/00d00979-f66e-4569-8380-cde221daaac1)

### 🟢 16.05:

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


***

# Wing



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