Well done! We now have a working API that allows us to stream a single file to clients. Now, let's start putting that on our webpage.

### IMPORTANT: Disabling your cache

There's one really annoying thing about web development, the **browser cache**. Most browsers aggressively cache files in order to send fewer requests to the server. However, when we are developing, we need to make sure that we see changes as soon as we make them. To ensure this, we use Chrome Developer Tools (DevTools) to disable the browser cache during development.

(If you're using a browser other than Chrome..... please use Chrome. Chromium is fine too.)

To disable cache (while DevTools is open):

1. Navigate to `localhost:8000` then right click anywhere on the page and click "Inspect Element". DevTools should pop up.
2. Click the "Network" tab. Then, click the "Disable Cache" checkbox inside the Network tab.

**IMPORTANT: This only disables cache while DevTools is open so keep DevTools open during development!**

Now, anytime we want to view the changes we make to the site, all we have to do is *refresh* (F5 or MacOnlyWeirdKey+R).

**Finally, make sure you can see the DevTools Console. This will display any errors so we can debug.**

### Step 1

Now that we're on `localhost:8000` and there are no errors in the console, let's get started by creating a new component and adding it to our page. We will call this component the `beats-playbar`.

Open `src/my-template.html`. It should look like this:

``` html
<dom-module id="my-template">
  <template>
    <style include="shared-styles">
      :host {
        display: block;
      }
    </style>

    content

  </template>

  <script>
    class MyTemplate extends Polymer.Element {
      static get is() { return 'my-template'; }
    }

    window.customElements.define(MyTemplate.is, MyTemplate);
  </script>
</dom-module>
```

This is the template used to create new Polymer components. Now copy it to a new file called `src/beats-playbar.html`. Then, replace `MyTemplate` with `BeatsPlaybar` and replace `my-template` with `beats-playbar`. **NOTE: Polymer requires that these names match the name of the HTML file, so be sure you use proper casing where required.**

Here's `beats-playbar.html`:

``` html
<dom-module id="beats-playbar">
  <template>
    <style include="shared-styles">
      :host {
        display: block;
      }
    </style>

    content

  </template>

  <script>
    class BeatsPlaybar extends Polymer.Element {
      static get is() { return 'beats-playbar'; }
    }

    window.customElements.define(BeatsPlaybar.is, BeatsPlaybar);
  </script>
</dom-module>

```

Now, let's go into our **application shell**, `beats-app.html`. This is the main entrypoint for Polymer in our app. It should look like this:

``` html
<!-- ... -->

<link rel="import" href="mdi.html">
<link rel="import" href="shared-styles.html">
<link rel="import" href="app-container.html">

<dom-module id="beats-app">
<!-- ... -->
</dom-module>
```

Add our element, `beats-playbar`, to the import list at the top so that the top of the file looks like this.

``` html
<!-- ... -->
<link rel="import" href="mdi.html">
<link rel="import" href="shared-styles.html">
<link rel="import" href="app-container.html">

<link rel="import" href="beats-playbar.html">

<!-- ... -->
```

Now, that we have our custom element imported, let's add it into our layout. Find the `div` with `class="layout-main"` and insert our component so that the file looks like this:

``` html
<div class="layout-main">
  <beats-playbar></beats-playbar>
</div>
```

Now try it! All you have to do is refresh the page with DevTools open. You should see the word "content" on the screen.

## Step 2

Next, we will apply basic styling to our playbar, including putting it at the bottom of the screen.

There are 3 parts to a Polymer component (and any webpage):

- HTML: The structure of the document
- CSS: How the document is styled, such as colors, etc.
- JS: How the document interacts with the user and other documents ("the code")

We will now edit the CSS of `beats-playbar.html` so that it is at the bottom of our page and has a visible background-color.

Let's add a background-color to the playbar. In the `style` section of `beats-playbar.html`:

``` css 
:host {
  display: block;
  background-color: black;
}
```

What's the problem?

<details> 
<summary>Solution</summary>
We can't see the text...

``` css
:host {
  display: block;
  background-color: black;
  color: white; /*now we can!*/
}
```

(If you didn't get this one, try searching "css set color" on Google. MDN (Mozilla Developer Network) should show up.)
</details>

Now, let's use a CSS variable to set the background-color to a nice color. Look inside `shared-styles.html`:

``` css
:host 
{
  --color-primary: var(--paper-indigo-900);
  --color-accent: var(--paper-deep-orange-600);
}
```

We have two custom CSS variables defined, `--color-primary` and `--color-accent`. You can change these to anything you wish. Here's a list of bright and ready-to-use Polymer-supported colors: [Google Color Guide](https://material.io/guidelines/style/color.html#color-color-palette). To change the color to red 500, for example, use `var(--paper-red-500)`.

Now, let's use our primary color in `beats-playbar`:

``` css
:host {
  display: block;
  background-color: var(--color-primary);
  color: white;
}
```

If the playbar is "IEEE indigo" now, :+1:. We can use any variable in the `:host` section of `shared-styles` because we explicitly included it in our file with `<style include="shared-styles">...</style>`.

Next, let's push our playbar to the bottom of the page using `fixed` Positioning (read [MDN guide on Positioning](https://developer.mozilla.org/en-US/docs/Web/CSS/position).

<details> 
<summary>Possible Solution</summary>

``` css
:host {
  display: block;
  background-color: var(--color-primary);
  color: white;
  position: fixed; /*fix on screen*/
  bottom: 0; /*fix so that playbar is 0px from bottom */
  left: 0; /*fix so that playbar is 0px from left */
  right: 0; /*fix so that playbar is 0px from right */
}
```

OR equally valid

``` css
:host {
  display: block;
  background-color: var(--color-primary);
  color: white;
  position: fixed; /*fix on screen*/
  bottom: 0; /*fix so that playbar is 0px from bottom */
  width: 100%; /*fix the screen width*/
}
```

</details>