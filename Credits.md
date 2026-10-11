# Credits

Magic Fit stands on other people's work. Thank you to everyone below.

## Tools and code Magic Fit grew from

- **Weight Transfer** started as [Robust Weight Transfer](https://jinxxy.com/SentFromSpaceVR/robust-weight-transfer) by
  [sentfromspacevr](https://github.com/sentfromspacevr) (GPL-2.0-or-later). That add-on implements
  [Robust Skin Weights Transfer via Weight Inpainting](https://github.com/rin-23/RobustSkinWeightsTransferCode) by
  Rinat Abdrashitov et al., and parts of their code are used under the MIT License.
- **Rebuild UVs** uses Blender's own *Minimum Stretch* unwrapper and island packing.
- **Customize+:** the template math reproduces [Customize+](https://github.com/Aether-Tools/CustomizePlus) by
  Aether-Tools, worked out from its source code.

## Bundled libraries

- [SciPy](https://scipy.org) (BSD-3-Clause)
- [robust-laplacian](https://github.com/nmwsharp/robust-laplacian-py) by Nicholas Sharp (MIT)
- The model, Havok and animation readers of [XIVPy](https://github.com/Arrenval/XIVPy) by Arrenval (GPL-3.0), which Face
  uses to read the game's faces

## Game data

- The skeleton and head data for Customize+ and Hair come from the game's files, through TexTools' skeleton and face
  exports and Instant Edit's game export, read with Yet Another Addon's reader.
- The IVCS and YAS bones come from the Yet Another Devkit's skeleton.
- Only bone positions and a rough head shape are included. None of the game's models are.
- Bust Size uses the game's two bust ranges from its racial scaling table.
- **Face includes none of the game's data.** It reads the faces from your own game install and keeps them on your
  computer.

## License

Magic Fit is licensed under the [GNU General Public License v3.0 or later](https://github.com/link-0402/MagicFit/blob/main/magic_fit/LICENSE).
To build it from source, run the tests or see how the tools work inside, read the
[development notes](https://github.com/link-0402/MagicFit/blob/main/docs/development.md).
