## install/enable MongoDB on docker:
docker run --name test-mongodb -p 27017-27019:27017-27019 -d mongo:latest

## Structure project
```
dist
src -> controllers
    -> models
    -> routes
    -> app.js
package.json
tsconfig.json
```
## Dependency 
```
npm i body-parser express mongoose
npm i -D nodemon ts-node typescript @types/node @types/mongoose @types/express
```

## Config Typescript
### tsconfig.json
```
  "target": "ESNEXT",                          /* Specify ECMAScript target version: 'ES3' (default), 'ES5', 'ES2015', 'ES2016', 'ES2017', 'ES2018', 'ES2019', 'ES2020', or 'ESNEXT'. */
  "outDir": "./dist",                        /* Redirect output structure to the directory. */
  "rootDir": "./src",                       /* Specify the root directory of input files. Use to control the output directory structure with --outDir. */

```

### package.json
```
  "scripts":{
    "start": "node dist/app.js",
    "dev": "nodemon src/app.ts",
    "build": "tsc -p ."
  }
```
## App.js
## Routes

## Controller
## Model