# This is jconsole

Welcome! I'm glad you are here

Lets make it quick. 

### Import the script
`<script src="https://jackcrane.github.io/static/cdn/jconsole.js" type="text/javascript"></script>`

### The commands
jconsole supports several simple colors including
- Red `jconsole.color.red.log(content)`
- Orange `jconsole.color.orange.log(content)`
- Yellow `jconsole.color.yellow.log(content)`
- Green `jconsole.color.green.log(content)`
- Blue `jconsole.color.blue.log(content)`
- Purple `jconsole.color.purple.log(content)`
- Teal `jconsole.color.teal.log(content)`

If the color you want doesn't fall in one of those, or you want custom CSS, just use this:
`jconsole.css.log(content,CSS)`
You can put _any CSS you want_ in the CSS argument, separated by semicolons.

### Some of my favorite CSS with jconsole (some of it is quite long)
#### Wavy underline

```
jconsole.css.log('hello world','text-decoration: underline;-webkit-text-decoration-color: salmon;text-decoration-color: salmon;-webkit-text-decoration-style: wavy;text-decoration-style: wavy;')
```

