When launching the game with the mod enabled, a file named `config.json` will be created inside the main mod folder (if it does not exist already) that allows you to set default configs for when cars spawn. The file looks something like this:

```json
{
  "Configs": [
    {
      "LiveryName": "LiveryId1",
      "DefaultIds": [
        "ModificationId1",
        "ModificationId2",
        "ModificationId3"
      ]
    },
    {
      "LiveryName": "LiveryId2",
      "DefaultIds": [
        "ModificationId4"
      ]
    }
  ]
}
```

You can add an entry for each livery you want to affect. You can also specify multiple modifications at once, if you want to combine them.

>[!NOTE]
> If you want to affect all liveries of a car type (i.e. all 4 autorack colours), you will have to add an entry for each livery.

>[!TIP]
> Leave the DefaultIds array empty to make a livery never spawn with a modification.
> Omit the entry entirely to not affect chances instead.

>[!WARNING]
> If 2 modifications are not compatible, the first one on the list takes precedence.