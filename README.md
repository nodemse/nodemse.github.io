# nodemse.github.io

Portfolio de Noam (nodemse) : https://nodemse.github.io/

Site statique (HTML/CSS + Three.js). Le bundle `assets/main.js` est généré depuis `src/main.js` avec esbuild :

```
npm i three esbuild
npx esbuild src/main.js --bundle --minify --format=iife --outfile=assets/main.js
```
