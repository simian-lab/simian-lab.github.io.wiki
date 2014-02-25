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
