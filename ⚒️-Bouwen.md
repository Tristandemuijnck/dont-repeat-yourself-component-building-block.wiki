# Setup 🏗️
De bouwfase is begonnen met het opzetten van de codebase. Ik zorg ervoor dat de juiste file structuur wordt gebruikt en ik installeer de laatste versie van Svelte.

```
npm create svelte@latest
```
[Project Setup](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-building-block/commit/38af98ee71dd720fc0983dacdec22ed7eacdaed7)

# Atomic Design Components 🧬
Na het opzetten van het project ga ik aan de slag met het maken van de verschillende components. Ik volg hierbij de Atomic Design richting. Dit zorgt ervoor dat ik elk apart element robuust kan coderen en dit zorgt ervoor dat ik elementen kan hergebruiken.
 
## Atoms ⚛️
Als eerste zijn de Atoms aan de beurt. Voor dit project bestaan de atoms uit:

- Button
- Icon
- Input field
- Label 

Zie [Atomic Design componenten](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-building-block/wiki/%E2%9C%8F%EF%B8%8F-Ontwerpen#atomic-design) voor een overzicht.

### Button
Ik ben begonnen met het maken van de Button Atom. Deze button zal worden gebruikt binnen een formulier, maar omdat dit een Atom betreft zal deze ook op andere plekken gebruikt moeten kunnen worden. Om dit voor elkaar te krijgen zorg ik dat er een aantal variabelen zijn binnen de button die door gebruikers van deze Atom aangepast kunnen worden door een prop mee te sturen met de Atom. 

```html
// Button component
<button type="{btnType}">{btnText}</button>

// +page.svelte
<Button btnType="text" btnText="Inloggen"></Button>
```

<img src="https://github.com/Tristandemuijnck/dont-repeat-yourself-component-building-block/assets/43402897/ab80010d-ba48-4491-9b00-43f9c60ce08a" width=300>

De styling van deze Atom bevat ook een aantal van deze variabelen om de kleur aan te kunnen passen. Dit doe ik met behulp van een var() met als tweede parameter de fallback kleur voor als er geen waarde wordt meegegeven.

```css
/* Button component - <button> */
background-color: var(--btn-color, #1E1649);
```
```html
// +page.svelte
<Button btnType="text" btnText="Inloggen" --btn-color="green"></Button>
```

<img src="https://github.com/Tristandemuijnck/dont-repeat-yourself-component-building-block/assets/43402897/3218de12-dd9e-4ef8-a9ab-ee0cdc744299" width=300>

Ten slotte heb ik een focus state toegevoegd om de toegankelijkheid te verbeteren. Deze volgt ook de bovenstaande regel van het toevoegen van een variabele en een fallback kleur.

```css
/* Button component */
button:focus {
        outline: var(--btn-focus, #F25379) solid 2px;
    }
```

Zie [Button Atom](https://github.com/Tristandemuijnck/dont-repeat-yourself-component-building-block/commit/95d5c0065ca3db9dc5c033d0d4b5c3d5d76ae3c9) voor alle changes.

***

### Icon
Vervolgens ben ik aan de slag gegaan met de Icon Atom. Hierbij is het vooral van belang dat de icons responsive zijn. Dit heb ik gedaan met een in te stellen width en een auto height op de wrapper om de image. Op de image zelf staat 100% width & height. 

```html
// Icon component
<img src="/images/icons/{icon}" alt="">
```

```css
.icon {
    width: var(--icon-width, 0.8rem);
    height: auto
}

img {
    width: 100%;
    height: 100%;
}
```

```html
// +page.svelte
<Icon icon="arrow-right.svg" --icon-width="1.6rem"></Icon>
```

De icons zijn decoratief en hebben dus geen alt tekst nodig. 

***

### Input field
De volgende Atom waar ik aan ben gaan werken is het Input Field. Het input field zal onderdeel zijn van een formulier en zal samen met de label Atom een Molecule vormen voor een fieldset binnen het formulier. Ook binnen de input tag die ik voor deze Atom gebruik staan een paar variabele die aangepast kunnen worden door een parameter mee te geven aan de Atom. Denk hierbij aan het type, een placeholder, de name en de id van het input veld.

```html
// InputField Atom
<input type="{inputType}" placeholder="{inputPlaceholder}" name="{inputName}" id="{inputId}">

// +page.svelte
<InputField inputType="text" inputPlaceholder="Vul hier uw emailadres in" inputName="email" inputId="email"></InputField>
```

Uiteraard zijn ook hier weer opties om de kleur aan te passen van bijvoorbeeld de border of de background-color van het inputfield.

### Label
De laatste Atom van dit project is een Label. Het Label hoort bij een input field en wordt verbonden door middel van het `for` attribuut.

```html
// Label Atom
<label for="{labelFor}">{labelText}</label>

// +page.svelte
<Label labelFor="email" labelText="Emailadres"></Label>
```

## Molecules 🧩
Nu alle Atoms gemaakt zijn kan ik beginnen aan de Molecules. In dit project gaat hem om een enkele Molecule, het FormField. Het FormField bestaat uit 3 Atoms, Icon, Label en InputField. 

### Form Field
Ik begin bij het combineren van de Icon en Label Atom. Deze vormen samen 1 label voor het input field en moeten boven het input field komen te staan.

Beide Atoms worden in een `<span>` gezet, omdat deze te gebruiken is voor styling. Zo kan ik een display flex op deze twee Atoms zetten en ze naast elkaar zetten. Daaronder staat de InputField om zo het FormField compleet te maken.

```html
// FormField Molecule
<span>
    <Icon iconSrc="{iconSrc}" --icon-width="1.4rem"></Icon>
    <Label labelFor="{labelFor}" labelText="{labelText}"></Label>
</span>

<InputField inputType="{inputType}" inputPlaceholder="{inputPlaceholder}" inputName="{inputName}" inputId="{inputId}"></InputField>
```

```css
span {
    display: flex;
    flex-direction: row;
}
```

Ook hier maak ik gebruik van variabelen om bijvoorbeeld de text van het label te bepalen. Deze kan ik meesturen op de +page.svelte page waar het component wordt gebruikt.

```html
<FormField
	iconSrc="/images/icons/email.svg"
	labelFor="email"
	labelText="Emailadres"
	inputType="text"
	inputPlaceholder="Vul hier uw emailadres in"
	inputName="email"
	inputId="email"
></FormField>
```

## Organisms 🌿
Ten slotte ga ik het Login Form Organism maken. Deze Organism combineert, in het geval van de login form, een FormField Molecule en een Button Atom met elkaar.

```html
<form action={formAction} method={formMethod} use:enchance={handleSubmit}>
	<div class="form-content">
		<FormField
			iconSrc="/images/icons/email.svg"
			labelFor="email"
			labelText="Emailadres"
			inputType="text"
			inputPlaceholder="Vul hier uw emailadres in"
			inputName="email"
			inputId="email"
		></FormField>
	</div>

	<Button btnType="text" btnText="Inloggen"></Button>
</form>
```

Vervolgens wordt ook deze ingeladen in de `+page.svelte`.
