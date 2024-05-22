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

**javascript results**

Met een script zorg ik ervoor als de switch checked is dat er een animatie uitgevoerd word aan de body en de divs die text weergeven

<img width="500px" src="https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/da0cde3c-1c81-4d50-95d3-1d85cac436c5">

# Picker

## analyse
Een picker word gebruikt om iets van een lijstje op een snelle manier iets te kiezen. het handige van dit is dat je er voor kan kiezen om een dropdownlijst te zien als je er op klikt of dat je simpel weg de naam scrhijft van de persoon waar je naar opzoek bent.

## schets

## bouwen

**HTML**

```html
<form>
      <input type="text" list="docenten-lijst"/>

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
</form

```
## results

**Html only**
Met de html layout heb ik hem helemaal werkend gekregen. Of je nou css en javascript gebruikt of niet, je kan altijd erin typen of met de dropdown zelf iets kiezen

![Schermafbeelding 2024-05-22 111832](https://github.com/J3SS3HVA/progressive-enhancement/assets/144009667/60a3a662-83c8-4846-b5e1-0b12ee041838)
