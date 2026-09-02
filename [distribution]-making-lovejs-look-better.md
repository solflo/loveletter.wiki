there are two files you can edit to change the look of lovejs: love.css (inside the theme folder) and index.html. it helps to have a little knowledge of html / css so you can tell what you’re looking at, but love.css should be mostly intuitive, and it’s what lets you customize the colors. you can delete the line `background-image: url(bg.png);` to remove the default background image. i also like adding `opacity: 60%;` to the footer, just so it stands out less.

in index.html, i remove the line with `<h1>title</h1>`, because i prefer the cleaner look to my pages. whenever it says, for example, `loadingContext.fillStyle = "rgb(55, 59, 68)";`, that’s a color and you can also change it for further customization. the first time it appears is the background color, and the second is the text.

after changing the files, i recommend copying them to another location, because if you use makelove again for that project they’ll be overriden, which is really annoying -_-

as for the itch page itself, i set the embed options to “embed in page” instead of “click to launch on fullscreen”, and make sure the “fullscreen button” option is unchecked since lovejs’ works better and there’s no need for two different fullscreen buttons.

[love note](https://solflo.neocities.org/etc/loveletter/lovenote.html) is also an option, though that's different.

## my css

of course it goes without saying i'm hopelessly dependent on css variables. edit `--dark` and `--light` at the top and save yourself the time of editing two (2) values.

```css
* {
    box-sizing: border-box;
    --dark: #373b44;
    --light: #ffffff;
}

body {
    font-family: sans-serif;
    margin: 0;
    padding: none;
    background: var(--dark);
    color: var(--light);
}

footer {
    font-size: 12px;
    padding-left: 10px;
    position:absolute;
    bottom: 0;
    width: auto;
    opacity: 60%;
}

button {
    font-family: inherit;
    background: var(--light);
    color: var(--dark);
    font-size: inherit;
}

/* Links */
a {
    color: #9badb7;
}

a:hover {
    color: #fccfe6;
    /* filter: brightness(3); */ /* this can save time deciding a hover color */
}

/* the canvas *must not* have any border or padding, or mouse coords will be wrong */
#canvas {
    padding-right: 0;
    display: block;
    border: 0px none;
    visibility: hidden;
}

```