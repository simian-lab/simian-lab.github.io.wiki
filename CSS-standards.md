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
