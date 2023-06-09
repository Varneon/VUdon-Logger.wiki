You may have noticed that the UdonConsole doesn't convert tags like `<color=silver>` and `<color=magenta>`, this is because UdonConsole was recently migrated to use [`TextMeshProUGUI`](https://docs.unity3d.com/Packages/com.unity.textmeshpro@2.1/api/TMPro.TextMeshProUGUI.html).

TextMeshPro doesn't support all of the same rich text colors as Unity UI's rich text supports:
* **Unity UI:** https://docs.unity3d.com/2018.3/Documentation/Manual/StyledText.html
* **TextMeshPro:** https://docs.unity3d.com/Packages/com.unity.textmeshpro@2.2/manual/RichTextColor.html

It is generally recommended to use the hex values for color tags for logging instead of shorthands to ensure universal support.

Use this table to check the supported colors and adjust your existing shorthand colors to hex values to make them supported with TextMeshPro:

| Color Name | Unity | TMP | Hex Value | Swatch |
| :- | :-: | :-: | :-: | :-: |
| `aqua` / `cyan` | :heavy_check_mark: | :x: | `#00ffff` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/00ffff?style=round'/></a> |
| `black` | :heavy_check_mark: | :heavy_check_mark: | `#000000` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/000000?style=round'/></a> |
| `blue` | :heavy_check_mark: | :heavy_check_mark: | `#0000ff` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/0000ff?style=round'/></a> |
| `brown` | :heavy_check_mark: | :x: | `#a52a2a` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/a52a2a?style=round'/></a> |
| `darkblue` | :heavy_check_mark: | :x: | `#0000a0` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/0000a0?style=round'/></a> |
| `fuchsia` / `magenta` | :heavy_check_mark: | :x: | `#ff00ff` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/ff00ff?style=round'/></a> |
| `green` | :heavy_check_mark: | :heavy_check_mark: | `#008000` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/008000?style=round'/></a> |
| `grey` | :heavy_check_mark: | :x: | `#808080` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/808080?style=round'/></a> |
| `lightblue` | :heavy_check_mark: | :x: | `#add8e6` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/add8e6?style=round'/></a> |
| `lime` | :heavy_check_mark: | :x: | `#00ff00` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/00ff00?style=round'/></a> |
| `maroon` | :heavy_check_mark: | :x: | `#800000` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/800000?style=round'/></a> |
| `navy` | :heavy_check_mark: | :x: | `#000080` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/000080?style=round'/></a> |
| `olive` | :heavy_check_mark: | :x: | `#808000` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/808000?style=round'/></a> |
| `orange` | :heavy_check_mark: | :heavy_check_mark: | `#ffa500` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/ffa500?style=round'/></a> |
| `purple` | :heavy_check_mark: | :heavy_check_mark: | `#800080` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/800080?style=round'/></a> |
| `red` | :heavy_check_mark: | :heavy_check_mark: | `#ff0000` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/ff0000?style=round'/></a> |
| `silver` | :heavy_check_mark: | :x: | `#c0c0c0` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/c0c0c0?style=round'/></a> |
| `teal` | :heavy_check_mark: | :x: | `#008080` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/008080?style=round'/></a> |
| `white` | :heavy_check_mark: | :heavy_check_mark: | `#ffffff` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/ffffff?style=round'/></a> |
| `yellow` | :heavy_check_mark: | :heavy_check_mark: | `#ffff00` | <a href='#'><img valign='middle' src='https://readme-swatches.vercel.app/ffff00?style=round'/></a> |