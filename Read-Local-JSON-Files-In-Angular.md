How to read local JSON files in Angular 7|8|9 application to get ride of this error you’ll see an error in your console, which will say “Consider using _‘–resolveJsonModule’_ to import module with _‘.json’_ extension”. 

Even though for some case this setting is enable, you'll probably see from Angular 9 
"Cannot find module _'./your-file.json'.ts(2307)_"

steps:
* Add new folder under src/ named @custom-types
* Add new file _json-typings.d.ts_
* updated _json-typings.d.ts_ with the following code
  ``` 
   declare module '*.json' {
     const value: any;
     export default value;
   }

  ```
* Update your _tsconfig.json_ file in _compilerOptions_ object add/update _paths_ object under with:

```
"*": [
        "src/@custom-types/*"
      ]

```
* So, you're good to go with import json:
    
     `  import ObjData from './your-file.json' `
