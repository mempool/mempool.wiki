If you want to change the default language `'en-US'` to any other, you must update the file `frontend/angular.json` adding the option `localize`. 

Example:

```json
 "architect": {`
        `"build": {`
          `"builder": "@angular-devkit/build-angular:browser",`
          `"options": {`
            `"localize": ["zh"],
            ...
```