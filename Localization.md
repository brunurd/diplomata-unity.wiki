Diplomata localization is based on a pseudo-dictionary class with a key value relation, the `LanguageDictionary`.  

Every multi language text is a array of `LanguageDictionary`, so contents after stored will look like this:  

```JSON
"content":[
  {
    "key":"English",
    "value":"Broccoli are cool."
  },
  {
    "key":"Portuguese",
    "value":"Brócolis são legais."
  },
  {
    "key":"Spanish",
    "value":"Brócoli son legales."
  }
]
```

The way to get a content as string is using the `DictionariesHelper`, Like this: `DictionariesHelper.ContainsKey(content,"English").value`.