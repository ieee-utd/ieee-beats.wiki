### Verify your file so far

Let's make sure `beats-playbar.html` is working properly. If you're having problems, compare your file to the one below. Remember: there isn't one right answer!

<details>
<summary>Possible Beats Playbar File</summary>

``` html
<dom-module id="beats-playbar">
  <template>
    <style include="shared-styles">
      :host {
        display: block;
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
      }
      paper-card {
        display: block;
        background-color: var(--color-primary);
        color: white;
        padding: 16px;
      }
      paper-icon-button {
        --paper-icon-button-ink-color: white;
        margin-left: 6px;
        margin-right: 6px;
      }
      paper-icon-button.play {
        width: 48px;
        height: 48px;
        color: var(--color-accent);
      }
      div.bar-container {
        @apply --layout-horizontal;
        /*@apply --layout-center-justified;*/
        @apply --layout-justified;
        @apply --layout-center;
      }
      div.bar-container > .left {
        @apply --layout-horizontal;
        @apply --layout-flex;
        @apply --layout-start-justified;
      }
      div.bar-container > .right {
        @apply --layout-horizontal;
        @apply --layout-flex;
        @apply --layout-end-justified;
      }
      paper-slider.volume {
        --paper-slider-active-color: white;
        --paper-slider-knob-color: white;
        width: 100px;
      }

      paper-slider.position {
        @apply --layout-flex;
        --paper-slider-active-color: var(--color-accent);
        --paper-slider-knob-color: var(--color-accent);
      }
      span.time {
        padding: 12px;
        font-size: 18px;
        opacity: 0.7;
      }
    </style>

    <paper-card>
      <div class="bar-container">
        <span class="time">0:00</span>
        <paper-slider value="0" min="0" max="120" class="position"></paper-slider>
        <span class="time">-2:00</span>
      </div>

      <div class="bar-container">
        <div class="left">
          <paper-icon-button icon="mdi:repeat"></paper-icon-button>
          <paper-icon-button icon="mdi:shuffle"></paper-icon-button>
        </div>
        <div class="center">
          <paper-icon-button icon="mdi:rewind-outline"></paper-icon-button>
          <paper-icon-button icon="mdi:play" class="play"></paper-icon-button>
          <paper-icon-button icon="mdi:fast-forward-outline"></paper-icon-button>
        </div>
        <div class="right">
          <paper-slider value="50" class="volume"></paper-slider>
          <paper-icon-button icon="mdi:volume-high"></paper-icon-button>
        </div>
      </div>
    </paper-card>

  </template>

  <script>
    class BeatsPlaybar extends Polymer.Element {
      static get is() { return 'beats-playbar'; }

      static get properties() { return {
        position: { type: Number, value: 102 },
        length: { type: Number, value: 130 }
      }}
    }

    window.customElements.define(BeatsPlaybar.is, BeatsPlaybar);
  </script>
</dom-module>
```

</details>

### Step 1

Now, we will learn about Polymer **data binding**. Data binding is a way to create **properties** that display on your webpage. For example, if you have the following in JS...

``` js
class BeatsPlaybar extends Polymer.Element {
   static get is() { return 'beats-playbar'; }

   //list of properties
   static get properties() { return 
     {
        hello: { type: String, value: "Hello World!" } //"hello" is a property
     }
   }
}
```

... we can render it on our html like this:

``` html
<template>
  [[hello]]
</template>
```

The screen will then display `Hello World!`. 

***

##### One-Way vs. Two-Way Bindings

- `[[property]]` means to place the value of the `property` in place of the binding. This is a **one-way binding**.
- `{{property}}` is a **two-way binding**. If we bind the value of an input field using a two-way binding, when the text field changes, the property changes and vice versa.

***

So let's create a property called `position` to store the current position, in seconds, of the player in the current song AND a property called `length` to hold the length of the current song, in seconds. We will also give test values to these properties. We will put this in the `<script>` section of `beats-playbar.html`.

``` js
class BeatsPlaybar extends Polymer.Element {
   static get is() { return 'beats-playbar'; }

   //list of properties
   static get properties() { return 
     {
        position: { type: Number, value: 102 },
        length: { type: Number, value: 130 }
     }
   }
}

window.customElements.define(BeatsPlaybar.is, BeatsPlaybar);
```

Now let's display these values in place of our current times.

``` html
<div class="bar-container">
  <span class="time">[[position]]</span>
  <paper-slider value="{{position}}" min="0" max="[[length]]" class="position"></paper-slider>
  <span class="time">-2:00</span>
</div>
```

** NOTE: It is important that the value binding on the `paper-slider` is a **two-way binding**. If it wasn't, when we change the slider, the time will not update properly. **

Try it! Notice how when you finish sliding the slider, the time on the left updates?