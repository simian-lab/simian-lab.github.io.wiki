# General Formating:
- Use HTML5.
```HTML
<!DOCTYPE html>
```
- Indent with two spaces at a time (do not mix tabs and spaces).
```HTML
<ul>
  <li>Fantastic
  <li>Great
</ul>
```
- Use only lowercase.
```HTML
<!-- Not recommended -->
<A HREF="/">Home</A>
<!-- Recommended -->
<img src="google.png" alt="Google">
```
- When quoting attributes values, use double quotation marks.
```HTML
<!-- Not recommended -->
<a class='maia-button maia-button-secondary'>Sign in</a>
<!-- Recommended -->
<a class="maia-button maia-button-secondary">Sign in</a>
```
# HTML Style rules:
- Use UTF-8 (no BOM).
```HTML
<meta charset="utf-8">
```
- Do not use entity references.
```HTML
<!-- Not recommended -->
The currency symbol for the Euro is &ldquo;&eur;&rdquo;.
<!-- Recommended -->
The currency symbol for the Euro is “€”.
```
- Provide alternative contents for multimedia.
```HTML
<!-- Not recommended -->
<img src="spreadsheet.png">
<!-- Recommended -->
<img src="spreadsheet.png" alt="Spreadsheet screenshot.">
```
- Use HTML according to its purpose( Use elements for what they have been created for)
```HTML
<!-- Not recommended -->
<div onclick="goToRecommendations();">All recommendations</div>
<!-- Recommended -->
<a href="recommendations/">All recommendations</a>
```
# Scripts
- Always place scripts at the end of the body tag.