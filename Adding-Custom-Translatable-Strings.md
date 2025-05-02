# Good practice

It is generally considered good practice to make multiple translation files, each with a different purpose, as it is not possible to put categories inside translation files.

# Untranslated Strings

TODO

# Creating a translation file

To create your own custom translation file, you must create a `.localization.json` file, which will contain the following :

```json
{
  "key1": {
    "default": "default if none is found",
    "en-US": "your american string",
    "en": "your english, non american string",
    "pt-BR": "sua string traduzida em português brasileiro"
  },
  "key2": {
    "default": "another string!"
  }
}
```

The name before the `.localization.json` is your table name.

> [!NOTE]
> For instance, if your file is named `LeetramsSillyItems.localization.json`, your table name would be `LeetramsSillyItems`.

# Referencing a translated string

### In C#

This is pretty straightforward, just use the following method : 
```cs
new LocalizedString("TableName", "KeyName");
```

> [!TIP]
> Your table name must match the actual file name, as explained previously.

### In an `.hasteitem.json` file

In your item json file, anytime you see an "m_TableReference", or "m_TableEntryReference", you have a translatable string the game is trying to load.
Replace it with your own table name and key. 

```json
"m_TableReference": {
  "m_TableCollectionName": "YourTableName"
},
"m_TableEntryReference": {
  "m_KeyId": 0,
  "m_Key": "YourItemKey"
},
```

> [!TIP]
> Your table name must match the actual file name, as explained previously.