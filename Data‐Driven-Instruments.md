Since [1.1.0](releases/1.1.0), **Glissando** entirely removes the `instrument` block state property from the note block and replaces it with an extensive data-driven system. This article assumes you have a basic knowledge of data pack schemas and that you already have both a resource pack and data pack project each with `pack.mcmeta` files for their appropriate format versions. You can find out more information about data packs and resource packs [here][data-pack] and [here][resource-pack] respectively!

For this example, we will be working within the file structure shown below. You don't have to make all the files yet; I'll guide you through that as we go.

> ```
> 📂 <resource_pack>/
> ├── 📄 pack.mcmeta
> └── 📂 assets/
>     └── 📂 foo/
>         ├── 📂 lang/
>         │   └── 📄 en_us.json
>         ├── 📂 sounds/
>         │   └── 📂 note/
>         │       └── 📄 example.ogg
>         └── 📄 sounds.json
> ```

> ```
> 📂 <data_pack>/
> ├── 📄 pack.mcmeta
> └── 📂 data/
>     └── 📂 foo/
>         ├── 📂 tags/
>         │   └── 📂 block/
>         │       └── 📂 note_block_instruments/
>         │           └── 📄 example_instrument.json
>         └── 📂 glissando/
>             └── 📂 note_block_instrument/
>                 └── 📄 example_instrument.json
> ```

Note the seemingly extra `glissando/` directory step there. This is part of [Fabric API][fapi]'s dynamic registry system, and ensures compatibility with other mods that may add a registry with the same name.

Let's get started with the resource pack part of the tutorial!

## 🔉 Adding the sound
Before anything else, we should make sure we have a sound file in the `.ogg` file format that the instrument can point to:

> ```
> 📂 <resource_pack>/
> └── 📂 assets/
>     └── 📂 foo/
>         └── 📂 sounds/
>             └── 📂 note/
>                 └── 📄 example.ogg
> ```

Remember that note blocks are tuned to F♯ so your sound should be too! Also, putting it under `note/` is not really necessary. I just like doing what vanilla Minecraft does. Either way, make sure you're familiar with this path as we will need it for this next step.

Sounds don't register themselves by default. We need to add them to the `sounds.json` file, specifying an identifier and subtitle translation:

> ```
> 📂 <resource_pack>/
> └── 📂 assets/
>     └── 📂 foo/
>         └── 📄 sounds.json
> ```

```JSON
{
  "block.note_block.example_instrument": {
    "sounds": [
      "foo:note/example"
    ],
    "subtitle": "subtitles.block.note_block.note"
  }
}
```

Now we should have a sound file in the `.ogg` file format and a `sounds.json` file registering it!

## 🌐 Adding the instrument translation
We need to make sure the name of the instrument appears correctly inside the note block screen. To do this, add another `.json` file under the `lang/` directory. I will add one for American English:

> ```
> 📂 <resource_pack>/
> └── 📂 assets/
>     └── 📂 foo/
>         └── 📂 lang/
>             └── 📄 en_us.json
> ```

```JSON
{
  "foo.note_block_instrument.example_instrument": "Example Instrument"
}
```

For the translation tag, it is my recommendation to use the `"<namespace>.note_block_instrument.<name>"` format. This reduces the chance of conflicts, upholds convention and makes it clean to an end user, but it can ultimately be whatever you want. You just need to be able to recall it later when we register our instrument.

## 🏷️ Adding the block tag
We can move over to the data pack side directory now, because we need to specify the blocks the note block should depend on in order to adopt the instrument's properties. In this example, we will use copper blocks.

> ```
> 📂 <data_pack>/
> └── 📂 data/
>     └── 📂 foo/
>         └── 📂 tags/
>             └── 📂 block/
>                 └── 📂 note_block_instruments/
>                     └── 📄 example_instrument.json
> ```

```JSON
{
  "values": [
    "minecraft:copper_block"
  ]
}
```

## 🗃️ Writing the note block instrument
We're ready to add the note block instrument! You can write this however you want as long as the codec below is validated.

> ```
> 📂 <data_pack>/
> └── 📂 data/
>     └── 📂 foo/
>         └── 📂 glissando/
>             └── 📂 note_block_instrument/
>                 └── 📄 example_instrument.json
> ```

```JSON
{
  "blocks": "#foo:note_block_instruments/example_instrument",
  "description": {
    "translate": "foo.note_block_instrument.example_instrument"
  },
  "octave": 0,
  "sound_event": "foo:block.note_block.example_instrument"
}
```

Make sure your sound event is the identifier you specified in `sounds.json`, the translated text object has the correct identifier, and the block tag (if you've used one) points to the correct place.

| Field | Allowed values | Default value | Description |
| :---: | :---: | :---: | :---: |
| `sound_event` | Any sound event ID as specified in `sounds.json` | `minecraft:ui.button.click` | The sound that should play when the note block is powered or hit. |
| `range` | Any positive float | 48.0 | The maximum distance in blocks away from the note block this sound should be audible from. All vanilla instruments use the default value. |
| `blocks` | Any block ID list or tag | | The blocks that should cause a note block to adopt this instrument. |
| `description` | Any text object | `"translate": "glissando.unknown_instrument"` | How this instrument should be referred to inside **Glissando**'s note block GUI. All translations are expected to be present in the client's resources. Useless for instruments in the `untunable` tag.
| `octave` | Any integer | 3 | The octave number given to the first note in the note block's scale, used to extrapolate the octaves of the other 24 notes. Not used for anything other than extra GUI information.  Useless for instruments in the `untunable` tag. |

## 🔇 The top and untunable tags
Mob head-style instruments work a little differently to normal instruments in that they:
1. Activate when the block is placed on top of the note block instead of underneath.
2. Cannot be tuned; they play the same pitch of sound regardless of whichever note is selected. Clicking the note block causes it to play instead of opening its GUI.

Both of these specifications are individually appointable for any note block instrument you make. Note block instrument identifiers added to the `top` tag will be considered "top" instruments, while note block instrument identifiers added to the tag `untunable` will be unable to change pitches.

> ```
> 📂 <data_pack>/
> └── 📂 data/
>     └── 📂 minecraft/
>         └── 📂 tags/
>             └── 📂 glissando/
>                 └── 📂 note_block_instrument/
>                     ├── 📄 top.json
>                     └── 📄 untunable.json
> ```

```JSON
{
  "replace": false,
  "values": [
    "foo:example_instrument"
  ]
}
```
***

## 🎉 It works!
Give yourself a pat on the back. You deserve it!

![It works!](https://github.com/user-attachments/assets/fd608134-f4d0-4d7a-8a74-03c619a49979)

[data-pack]: https://minecraft.wiki/w/Tutorial:Creating_a_data_pack
[resource-pack]: https://minecraft.wiki/w/Tutorial:Creating_a_resource_pack
[fapi]: https://modrinth.com/mod/fabric-api