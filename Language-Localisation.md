One of our goals of DeimosC2 is to make it usable across the all user basis regardless of where they are located physically in the world or what language they speak. In order to achieve this we have included language localisation as part of the webserver and currently support:

* English
* French
* Russian
* Simplified Chinese

![Languages](https://user-images.githubusercontent.com/10518208/88308114-46213000-ccd2-11ea-9c0c-669b937b75f2.PNG)

## How can you add langauges?
In order to add support for other languages, or fix a bug in the current languages the following must be done:

1. All languages are located in the following directory as JSON: `DeimosC2/frontend/src/locales`
2. You can add another language by creating a new JSON file, translating English to that language, naming it to `[language code].json`, and saving it in the directory listed above.
    * Or you can edit one to fix mistakes by editing the present JSON file and issuing a PR
3. If you added one you can add it to the dropdown list by editing `DeimosC2/frontend/src/store/index.js` on line 39
```
langs: ["en", "ru", "fr","cn"],
``` 