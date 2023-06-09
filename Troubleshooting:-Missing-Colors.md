You may have noticed that the UdonConsole doesn't convert tags like `<color=silver>` and `<color=magenta>`, this is because UdonConsole was recently migrated to use [`TextMeshProUGUI`](https://docs.unity3d.com/Packages/com.unity.textmeshpro@2.1/api/TMPro.TextMeshProUGUI.html).

TextMeshPro doesn't support all of the same rich text colors as Unity UI's rich text supports:
* **Unity UI:** https://docs.unity3d.com/2018.3/Documentation/Manual/StyledText.html
* **TextMeshPro:** https://docs.unity3d.com/Packages/com.unity.textmeshpro@2.2/manual/RichTextColor.html

It is generally recommended to use the hex values for color tags for logging instead of shorthands to ensure universal support.

Use this table to check the supported colors and adjust your existing shorthand colors to hex values to make them supported with TextMeshPro:

| Color Name | Unity UI | TextMeshPro | Hex Value | Swatch |
| - | - | - | - | - |
| `aqua` (same as `cyan`) | :heavy_check_mark: | :x: | #00ffff | |
| `` | :heavy_check_mark: | :x: |  | |
| `` | :heavy_check_mark: | :x: |  | |