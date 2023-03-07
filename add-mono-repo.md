Для добавления нового пакета "Any Package" нужно:
1. Создать папку c именем нового пакета в `.\packages\`
2. В каталога нового пакета `cd .\packages\anyPackage `
 создать `package.json` со следующим содержанием 
<details>

```
{
  "name": "ᐸAny Packageᐳ",
  "version": "0.0.0-development",
  "description": "ᐸAny Package descriptionᐳ",
  "homepage": "https://github.com/Byndyusoft/ᐸRepository nameᐳ#readme",
  "bugs": {
    "url": "https://github.com/Byndyusoft/ᐸRepository nameᐳ/issues"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/Byndyusoft/ᐸRepository nameᐳ.git"
  },
  "license": "Apache-2.0",
  "author": "Byndyusoft",
  "main": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "files": [
    "dist",
    "src",
    "!dist/*.tsbuildinfo"
  ],
  "scripts": {
    "prebuild": "shx rm -rf ./dist",
    "build": "yarn run prebuild && yarn run build:src",
    "build:src": "tsc --project ./tsconfig.build.json"
  },
  "dependencies": {  
    "tslib": "^2.4.1"
  },
  "devDependencies": {
    "@byndyusoft/tsconfig": "1.2.0", 
    "shx": "0.3.4",
    "typescript": "4.9.4"
  },
  "engines": {
    "node": ">=16"
  }
}
```
</details>

Cоздать `tsconfig.json`  
<details>

```
{
  "extends": "@byndyusoft/tsconfig/tsconfig.node16.json",
  "compilerOptions": {
    // Emit
    "declaration": false,
    "declarationMap": false,
    "outDir": "./dist",
    "removeComments": true
  },
  "include": ["src", "test"]
}
```
</details>

Cоздать `tsconfig.build.json`   
<details>

```
{
  "extends": "./tsconfig.json",
  "include": ["src"]
}
```
</details>
3. Выполнить `yarn install` 
4. Для добавления пакета в зависимости выполнить `yarn workspace 'ᐸAppᐳ' add 'ᐸAny Packageᐳ'  `
