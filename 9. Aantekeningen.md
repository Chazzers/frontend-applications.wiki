# Werkproces

## De JavaScript Frameworks/Libraries

* Vue
* React
* Ember
* Svelte
* Wilde westen (Framework zelf maken of andere dan de bovengenoemde Frameworks)

## Gekozen JS Framework: Ember.js

Ember.js is een JavaScript Framework voor ambitieuze web developers. Het framework wordt gebruikt door de volgende bedrijven:

* Microsoft
* Intercom
* Netflix
* Heroku
* Skylight
* LinkedIn
* Square
* Zendesk
* Etc.

De templating engine die gebruikt wordt voor Ember is: Handlebars. Met deze templating engine worden dynamische tags aangegeven met `{{}}`. Met Handlebars is het mogelijk om dynamische html te maken aan de hand van bijvoorbeeld data.

### Klein onderzoek naar Handlebars

Een variabele in handlebars declareer je zo: ``{{name}}`` Als je een variabele heb die karakters bevat die je wilt injecteren moet je ``{{{name}}}`` doen. Want een karakter zoals: ``>`` wordt zonder 3x ``{}`` geïnjecteerd als &lt
Comments in handlebars schrijf je zo:

 ```
 {{!hahahahahaha}}
 ```

Als een comment bijzondere tekens bevat schrijf je het zo:
 ```
 {{!--hahahahahahah--}}
 ```

Handlebar comments worden niet automatisch laten zien in code
Een if statement schrijf je zo:
```
{{#if boolean}}
    blablabla
{{/if}}
```

Een block wordt dus geopend in Handlebars door middel van:
```
{{#}} {{/}}
```

Met Handlebars kun je een pad boven of onder de context komen door middel van: ``{{../occupation}}``
Handlebar helpers zijn:
- `if`
- `each`
- `unless`
- `with`
Deze helpers kunnen ook parameters meekrijgen en dat ziet er zo uit:
```
{{#helperName parameter1 parameter 2 …etc.}}
{{/helperName}}
```

Verdere info over Handlebars kan gevonden worden op: https://www.sitepoint.com/a-beginners-guide-to-handlebars/

### Globaal onderzoek naar Ember data

* Ember werkt met elk type back end.
* Veel developers gebruiken Ember Data.
* Ember Observer kan ook gebruikt worden om met data om te gaan.
* In Ember Data, zijn “models” objecten die de onderliggende data van de applicatie presenteren aan de user.
* Data opslaan in database
Ember Data maakt het “makkelijk” om gebruik te maken van indexedDB (Een manier om client side data op te slaan en handig voor grote hoeveelheden data).
* Er zijn vele downloadbare adapters en ingebouwde adapters die ervoor zorgen dat er met verschillende soorten servers te communiceren.
* Ember is ontwikkeld om met JSON:API te werken. (Formele specificatie voor het maken van conventionele robuuste en performant apis die ervoor zorgen dat clients en servers model data kunnen communiceren).
* Werkt ook met “streaming servers”.
* Model is het algemene model van hoe een object eruit ziet.
* Een record is de benaming van een object dat onderdeel is van een model.

* *Installeer de Ember browser addon voor het debuggen van de Ember applicatie*
* *Ember data model en het route model zijn verschillend van elkaar*

# Ember.JS

Gebruikers van Ember.JS en waarom

Inhoudsopgave

1. Waar wordt het voor gebruikt?
	1. De grote bedrijven
2. Ember.js
	* Pros
	* Cons

# Waar wordt het voor gebruikt?

Ember.js is an open source, free JavaScript client-side framework used for developing web applications. It allows building client side JavaScript applications by providing a complete solution which contains data management and an application flow. The original name of Ember.js was SproutCore MVC framework.

## De grote bedrijven

Square

Credit Card processing. Een bedrijf dat online betalingen verwerkt voor andere partijen.

Bustle

Website voor inspirerende uitspraken voor en door vrouwen.

TED

Bekend van de TED-talks. Sprekers komen op bezoek.

Netflix

Streamen van series en films op verschillende devices.

Heroku

Wordt gebruikt om applicaties mee te deployen. Zodat de applicatie publiekelijk is.

Microsoft

Groot bedrijf actief op elk gebied dat te maken heeft met computers.

LinkedIn

Social Media voor het zakenleven.

Twitch

Streaming dienst voor gamer en tegenwoordig ook voor andere partijen.

Yahoo!

Zoekmachine en mail cliënt. Voornamelijk populair in Amerika.

# Ember.js

[Called the best JavaScript framework in 2015](https://hackernoon.com/5-best-javascript-frameworks-in-2017-7a63b3870282), Ember.js is an open-source MVVM framework for creating one-page web apps. It combines the best features of its predecessors and competitors, like Angular and React, which makes Ember.js a perfect tool for creating complex multipage apps. Originally the framework was developed by SproutIt, but nowadays it gets support from Apple. It&#39;s used for TinderBox, Netflix, Apple Music, Yahoo!, LinkedIn, PlayStation Now, and Vine.

## Pros:

1. High performance;

2. Faster development due to Ember CLI;

3. Understandable documentation;

4. Two-way data binding;

5. Well-organized;

6. Own debugging tool (Ember Inspector).

## Cons:

1. Complications with processing quick changes;

2. The heaviest of the frameworks;

3. Smaller community and extensive amount of outdated tutorials on the web;

4. Difficult to learn;

5. Too big for small projects;

6. Slowly release new versions with few new options.

## Ember tutorial

### Ember quickstart tutorial

Om Ember.js beter te begrijpen heb ik de quickstart tutorial gevolgd. Hierin werd al snel duidelijk dat er met Ember.js gemakkelijk gewerkt kan worden via de Terminal en Ember-cli. De `ember-cli` kan geïnstaleerd worden door middel van npm (node package manager).
