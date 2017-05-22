You need to install globally kobol
```bash
npm install kobol -g
```
Then at the root of your project you need to install it locally
```bash
npm install kobol --save-dev
```
Create your kobolfile
```js
var kobol = require("kobol");
kobol.task({
    alias:'css',
    entry:'./tasks/css.js'
});
```
Prepare your script
```js
// css.js
var fs = require('fs');
var postcss = require('postcss');
var autoprefixer = require('autoprefixer');

fs.readFile('src/index.css', function(err, css){
  postcss([autoprefixer])
    .process(css, { from: 'src/index.css', to: 'public/index.css' })
    .then(function(result){
      fs.writeFile('public/index.css', result.css);
      if(result.map){
        fs.writeFile('public/index.css.map', result.map);
      };
    });
});
```
Then run and see the magic
```bash
kobol css
```