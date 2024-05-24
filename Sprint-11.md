✅ Je hebt minstens drie interactie componenten uitgewerkt en gedocumenteerd<br>
✅ De breakdownschetsen zijn opgenomen in je wiki<br>
✅ Bij elke schets staat een korte uitleg van de code<br>
✅ Je werk is te bekijken via GitHub Pages<br>

# Switch control

## analyse

een switch button word zorgt er voor dat je kan kiezen tussen 2 verschillende states

Het word bijvoorbeeld gebruikt om een thema van de website te veranderen.

## schets

<img width="500px" src="https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/8b4b1a64-fbe3-41a3-8157-d18cb6cada8d" >


## bouwen

**Html code**

Dit is hoe het eruit ziet in de code.
```html
<label class="switch">
	<input type="checkbox">
	<span class="slider"></span>
</label>
```
[CanIUse type=checkbox](https://caniuse.com/mdn-html_elements_input_type_checkbox)
Chekbox word goet supported door alle browsers op een paar hele oude versies na.

**css**

```css
.switch {
  position: relative;
  display: inline-block;
  width: 120px;
  height: 34px;
}

.switch input { 
  opacity: 0;
  width: 0;
  height: 0;
}

.slider {
  position: absolute;
  cursor: pointer;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: #ccc;
  -webkit-transition: .4s;
  transition: .4s;
}

.slider:before {
  position: absolute;
  content: "";
  height: 26px;
  width: 26px;
  left: 4px;
  bottom: 4px;
  background-color: white;
  -webkit-transition: .4s;
  transition: .4s;
}

input:checked + .slider {
  background-color: #2196F3;
}

input:focus + .slider {
  box-shadow: 0 0 1px #2196F3;
}

input:checked + .slider:before {
  -webkit-transform: translateX(84px);
  -ms-transform: translateX(84px);
  transform: translateX(84px);
}

/* Rounded sliders */
.slider.round {
  border-radius: 34px;
}

.slider.round:before {
  border-radius: 50%;
}
```
om er zeker van te zijn dat alles werkt heb ik nog een can i use test gepakt voor before en de + selector. Zowel alles word support dus hier is geen alternatief voor om het te fixen. Kortom is basis css en html voor iedereen toegankelijk
[CanIUse + selector](https://caniuse.com/css-sel2)
[CainIUse ::before](https://caniuse.com/mdn-css_selectors_before_animation_and_transition_support)

**Javascript**
```javascript
document.addEventListener('DOMContentLoaded', function() {
const checkbox = document.querySelector('.switch input[type="checkbox"]');
const divs = document.querySelectorAll('main div');
const body = document.querySelector('body');
const htmlElement = document.documentElement;


htmlElement.classList.add("js");
	
checkbox.addEventListener('change', function() {
	if (this.checked) {
		divs.forEach((div, index) => {
			setTimeout(() => {
				div.classList.add('animatie');
			}, index * 200); // 200ms delay between each animation
		});
		body.classList.add('bodyanimatie');
	} else {
		divs.forEach(div => {
			div.classList.remove('animatie');
		});
		body.classList.remove('bodyanimatie');
	}
});
});
```

## results

**html only results**

Zonder enkele styling is de switch button een normale checkbox. ook hiermee kunnen users die bepaalde css properties niet supporten nog steeds een standaard checkboxes gebruikt.
![Schermafbeelding 2024-05-21 115850](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/b3afd8a0-7ec7-4f09-9a9f-a461434e00fb)
![Schermafbeelding 2024-05-21 115905](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/5a22c190-59d5-4f6e-8cc9-a67f8275e0bc)

**css results**

Styling toegevoegd die een rainbow background heet + kleine animatie erin

![Schermafbeelding 2024-05-22 103526](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/a72c5a25-fa28-4cf1-aaec-16fc49c32ea3)

**javascript results + pleasurable animation**

Met een script zorg ik ervoor als de switch checked is dat er een animatie uitgevoerd word aan de body en de divs die text weergeven

<img width="500px" src="https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/da0cde3c-1c81-4d50-95d3-1d85cac436c5">

# Picker

## analyse
Een picker word gebruikt om iets van een lijstje op een snelle manier iets te kiezen. het handige van dit is dat je er voor kan kiezen om een dropdownlijst te zien als je er op klikt of dat je simpel weg de naam scrhijft van de persoon waar je naar opzoek bent.

## schets

<img width="500px" src="https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/111fe059-4487-43d5-9ed1-3ce833d121a9" >


## bouwen

**HTML**

heb hidden gegeven aan de color picker omdat hij zonder css niks kan.
```html
<form>
      <fieldset class="datalist">
        <input type="text" list="docenten-lijst" />

        <datalist id="docenten-lijst">
          <option value="Berat Zekaj"></option>
          <option value="Charley Muhren"></option>
          <option value="Cyd Stumpel"></option>
          <option value="Dorien Drees"></option>
          <option value="Joost Faber"></option>
          <option value="Justus Sturkenboom"></option>
          <option value="Koop Reijnders"></option>
          <option value="Krijn Hoetmer"></option>
          <option value="Sanne 't Hooft"></option>
          <option value="Suus ten Voorde"></option>
        </datalist>
      </fieldset>
      <fieldset class="colors" hidden>
        <input type="radio" id="purple" name="color-picker" value="PURPLE" />
        <label for="purple"></label>
        <input type="radio" id="blue" name="color-picker" value="BLUE" />
        <label for="blue"></label>
        <input type="radio" id="green" name="color-picker" value="GREEN" />
        <label for="green"></label>
        <input type="radio" id="yellow" name="color-picker" value="YELLOW" />
        <label for="yellow"></label>
      </fieldset>

      <!-- Hint: hoe kun je aan een invoerelement een lijst meegeven? -->
      <!-- De kleurcodes van FDND:
			#A675F5
			#050542
			#66E5BF
			#FFFC86
			-->
    </form>
```
**CSS**
```css
  /* Schrijf hier gewoon je CSS voor dit component */
      .datalist {
        background-color: var(--green);
        width: 20em;
        height: 10em;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        border-radius: 20px;
      }

      .purple {
        background-color: var(--purple);
      }

      .datalist input {
        border-radius: 5px;
        border: none;
        height: 2em;
        font-size: 16px;
        text-align: center;
        font-weight: 900;
        width: 10em;
      }

      .colors {
        display: flex;
        width: 4em;
        border: none;
        /* background-color: transparent; */
        box-shadow: 0px 0px 49px 15px rgb(0 0 0 / 25%);
        border-radius: 20px;
        visibility: visible;
      }

      .colors label {
        display: grid;
        place-items: center;
        line-height: 1;
        color: var(--green);
        width: 1.2em;
      }

      .colors label:hover:after {
        border: solid black 2px;
        width: min-content;
        height: 1em;
      }

      .colors label:nth-child(2) {
        color: var(--purple);
      }

      .colors label:nth-child(4) {
        color: var(--blue);
      }

      .colors label:nth-child(6) {
        color: var(--green);
      }

      .colors label:nth-child(8) {
        color: var(--yellow);
      }

      .colors label::after {
        content: "■";
        font-size: 2em;
      }

      .colors input {
        position: absolute;
        left: -9999em;
      }

```

**Javascript**

de script geeft de input voor de namen een nieuwe standaard van 4 em. en word groter als er een naam in komt die niet past

```javascript
    <script>
      document.addEventListener("DOMContentLoaded", function () {
        const datalist = document.querySelector(".datalist");
        const input = document.querySelector("input[type='text']");

        input.addEventListener("input", resizeInput); // bind the "resizeInput" callback on "input" event

        function resizeInput() {
          // Stel de breedte in op 4em plus de lengte van de ingevoerde tekst
          this.style.width = this.value.length + 4 + "em"; // Adjust for initial width
        }

        resizeInput.call(input); // immediately call the function to set initial width
      });
    </script>
```

## results

**Html only**
Met de html layout heb ik hem helemaal werkend gekregen. Of je nou css en javascript gebruikt of niet, je kan altijd erin typen of met de dropdown zelf iets kiezen

![Schermafbeelding 2024-05-22 111832](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/60a3a662-83c8-4846-b5e1-0b12ee041838)


**CSS**
Heb nu een basis css styling toegevoegd aan de picker

![csss](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/eb217235-daa3-46c3-bc8b-7ff0d42ecaf9)


**Javascript**
hier zie je dat de width anders is als er meer characters in de input zit


![cdc](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/ce8834f0-e18e-47e9-9c4d-e8e9d46fc809)
![cdcc](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/18b2d932-7a11-4efb-915a-112425f8471d)

### pleasurable

heb in de html en css een kleine animation toegepast die de background van de form animate waarin het input veld zit:
https://codepen.io/mohaiman/pen/MQqMyo
**html**

```html
  <ul class="circles">
          <li></li>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
          <li></li>
        </ul>
```

**css**
```css
.area {
        background: #4e54c8;
        background: -webkit-linear-gradient(to left, #8f94fb, #4e54c8);
        visibility: visible
      }

      .circles {
        position: relative;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        
      }

      .circles li {
        position: absolute;
        display: block;
        list-style: none;
        width: 20px;
        height: 20px;
        background: rgba(255, 255, 255, 0.2);
        animation: animate 25s linear infinite;
        bottom: -150px;
      }

      .circles li:nth-child(1) {
        left: 25%;
        width: 80px;
        height: 80px;
        animation-delay: 0s;
      }

      .circles li:nth-child(2) {
        left: 10%;
        width: 20px;
        height: 20px;
        animation-delay: 2s;
        animation-duration: 12s;
      }

      .circles li:nth-child(3) {
        left: 70%;
        width: 20px;
        height: 20px;
        animation-delay: 4s;
      }

      .circles li:nth-child(4) {
        left: 40%;
        width: 60px;
        height: 60px;
        animation-delay: 0s;
        animation-duration: 18s;
      }

      .circles li:nth-child(5) {
        left: 65%;
        width: 20px;
        height: 20px;
        animation-delay: 0s;
      }

      .circles li:nth-child(6) {
        left: 75%;
        width: 110px;
        height: 110px;
        animation-delay: 3s;
      }

      .circles li:nth-child(7) {
        left: 35%;
        top: 180px;
        width: 150px;
        height: 150px;
        animation-delay: 7s;
      }

      .circles li:nth-child(8) {
        left: 50%;
        width: 25px;
        height: 25px;
        animation-delay: 15s;
        animation-duration: 45s;
      }

      .circles li:nth-child(9) {
        left: 20%;
        width: 15px;
        height: 15px;
        animation-delay: 2s;
        animation-duration: 35s;
      }

      .circles li:nth-child(10) {
        left: 85%;
        width: 150px;
        height: 150px;
        animation-delay: 0s;
        animation-duration: 11s;
      }

      @keyframes animate {
        0% {
          transform: translateY(0) rotate(0deg);
          opacity: 1;
          border-radius: 0;
        }

        100% {
          transform: translateY(-1000px) rotate(720deg);
          opacity: 0;
          border-radius: 50%;
        }
      }
      /* animation end */
```
**results**

![cccccc](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/162e9d59-0e59-4acd-b823-36648997dca0)
