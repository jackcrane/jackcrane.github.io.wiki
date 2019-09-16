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

### Some of my favorite CSS with jconsole (some of it is quite long
#### Wavy underline

```
jconsole.css.log('hello world','text-decoration: underline;-webkit-text-decoration-color: salmon;text-decoration-color: salmon;-webkit-text-decoration-style: wavy;text-decoration-style: wavy;')
```

#### Pop-out text

```
jconsole.css.log('hello world','position: absolute;top: 50%;right: 50%;transform: translate(50%,-50%);text-transform: uppercase;font-family: verdana;font-size: 12em;font-weight: 700;color: #f5f5f5;text-shadow: 1px 1px 1px #919191,1px 2px 1px #919191,1px 3px 1px #919191,1px 4px 1px #919191,1px 5px 1px #919191,1px 6px 1px #,1px 7px 1px #919191,1px 8px 1px #919191,1px 9px 1px #919191,1px 10px 1px #919191,1px 18px 6px rgba(16,16,16,0.4),1px 22px 10px rgba(16,16,16,0.2),1px 25px 35px rgba(16,16,16,0.2),1px 30px 60px rgba(16,16,16,0.4);')