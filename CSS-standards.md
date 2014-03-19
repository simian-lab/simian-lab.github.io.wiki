#Naming Formatting:
- Names that are specific and reflect the purpose of the element should be preferred as these are most understandable and the least likely to change.
- Generic names are simply a fallback for elements that have no particular or no meaning different from their siblings
```CSS
/* Not recommended: meaningless */
#yee-1901 {}

/* Not recommended: presentational */
.button-green {}
.clear {}
/* Recommended: specific */
#gallery {}
#login {}
.video {}

/* Recommended: generic */
.aux {}
.alt {}
```
- Use **BEM** to provide context directly into the selector in order to make them easily understandable.
1. `.{{ name of component }}__{{ name of child-element }}`
2. `.{{ name of component }}--{{ name of modifier }}`
```CSS
.steps { }
.steps__item { }
.steps__item--first { }
.steps__item--last { }
.steps__item--active { }
.steps__item--done { }
.steps__link { }
```
- Naming Variables: Name the variables acording to the color and the purpouse on the proyect.
```CSS
$blue: #4183c4;
$primary-color: $blue;
```
#General Formatting:
- Indent by 2 spaces at a time (Don’t mix tabs and spaces).
```CSS
.example {
  color: blue;
}
```
- Use only lowercase
```CSS
/* Not recommended */
color: #E5E5E5;
/* Recommended */
color: #e5e5e5;
```
- Alphabetize declarations.
```CSS
background: fuchsia;
border: 1px solid;
-moz-border-radius: 4px;
-webkit-border-radius: 4px;
border-radius: 4px;
color: black;
text-align: center;
text-indent: 2em;
```
- Indent all block content.
```CSS
@media screen, projection {

  html {
    background: #fff;
    color: #444;
  }

}
```
- Use a semicolon after every declaration.
```CSS
/* Not recommended */
.test {
  display: block;
  height: 100px
}
/* Recommended */
.test {
  display: block;
  height: 100px;
}
```
- Use a space after a property name’s colon 
```CSS
/* Not recommended */
h3 {
  font-weight:bold;
}
/* Recommended */
h3 {
  font-weight: bold;
}
```
- The opening brace should be on the same line as the last selector in a given rule (Use a space between the last selector and the declaration block).
```CSS
/* Not recommended: missing space */
#video{
  margin-top: 1em;
}

/* Not recommended: unnecessary line break */
#video
{
  margin-top: 1em;
}
/* Recommended */
#video {
  margin-top: 1em;
}
```
- Separate rules using a new line.
```CSS
html {
  background: #fff;
}

body {
  margin: auto;
  width: 50%;
}
```
- Use single quotes for atribute selectors and property values.
```CSS
/* Not recommended */
@import url("//www.google.com/css/maia.css");

html {
  font-family: "open sans", arial, sans-serif;
}
/* Recommended */
@import url(//www.google.com/css/maia.css);

html {
  font-family: 'open sans', arial, sans-serif;
}
```
#File Organization
-The file should look something like this:

styles

├── components

│   ├── comments.scss

│   └── listings.scss

├── globals

│   ├── browser_helpers.scss

│   ├── responsive_helpers.scss

│   ├── variables.scss

├── plugins

│   ├── jquery.fancybox-1.3.4.css

│   └── reset.scss

├── sections

│   ├── issues.scss

│   ├── profile.scss

└── shared
    
   ├── forms.scss

   └── markdown.scss
##Sizing
- For sizing, we'll use rem.
```CSS
html { 
  font-size: 62.5%;
}
 
body {
  font-size: 1.4rem;  /* =14px */
}
h1 {
  font-size: 2.4rem;  /* =24px */
}
```
#CSS Specifity Guidelines
- If you must use an id selector (``#selector``) make sure that you have no more than one in your rule declaration. A rule like ``#header .search #quicksearch { ... }`` is considered harmful.
- When modifying an existing element for a specific use, try to use specific class names. Instead of `.listings-layout.bigger` use rules like `.listings-layout.listings-bigger`. 
- The class names `disabled`, `mousedown`, `danger`, `hover`, `selected`, and `active` should always be namespaced by a class (`button.selected` is a good example).