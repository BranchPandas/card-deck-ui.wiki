
# What will the UI look like?

It will be similar to sitting around a table playing a card game. 
You will be able to hold your card and move them.
You will see other players around the table and see floating video elements above the cards (showing other players video feed)
You will be able to slightly look around via the gyroscope API if available


## Table component

A perfect circle "round table" in the middle
CSS will be used to transform the table in space (Transform style property)

## Card Component

This will have the same dimensions as a card. Card faces are loaded via a sprite and mapped the the card elements.
Cards are touch/drag/click sensitive.

## Player Component

There can be a client-player and adversary-players.

The client-player is the one playing the game via their phone.
Their cards are up in front, as if holding the phone is the same as holding the cards.
The cards are spread fanned out in the hand. You can still see the table and other players.

The adversary player, holds card in the fanned position. You can only see the backs of the card.
We won't render the card faces on the adversary (to prevent cheating)


# Animation technique 

The cards will have a style `transition: position 0.4s`

The animation from card to table requires a projection method.
This projection method will help with setting cards down and picking them up.


# Custom components

Custom components are one of the ways to create reusable logic contained in html tags. Don't include other frameworks.
Custom HTML components come in two flavors: Normal version and shadow dom version. We are using the normal version.
So if when researching custom HTML components, you hear about using the shadow dom, just ignore the shadow dom parts of the example. 

> The shadom dom is basically like an IFrame and makes it harder to interact with the component from the outside. The normal version works as you'd expect with HTML. You can alter the styles and logic from outside the component.


Here's an example component folder

```js
// components/card/index.js

import { createCustomElement } from "../custom-html-element";
import cardTemplate from "./index.html.txt";
import style from "./style.scss";
import cardSprite from "../../assets/card-skins/captainlaptop.itch.io.jpg";


createCustomElement('card-component',  // <----------- Define a name for the new HTML tag (must be unique)
function() {
    /* 
    This function body is evaluated after the element has been added to the DOM
    
    Access it with the `this` keyword
    */ 
}, 
cardTemplate, style, // <------- Pass the html template and any styles
{
    attributes: ['rank', 'suit']  // <--------- Pass attributes that you want to be able to pass to the component
})
```

```html
<!-- components/card/index.html.txt
Note the use of template strings 
-->
<div class="card"> Card ${rank ? "Rank: " + rank : ""} ${suit ? "Suit: " + suit : ""}</div>
```

```html
<!-- 
 pages/game-room 
 
 This is an example of how the client file would use the component.
 -->

 <card-component suit="hearts" rank="2"></card-component> 

```
    


