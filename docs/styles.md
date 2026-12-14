---
layout: default
title: Style gallery
nav_order: 2
---

# Style gallery

Text FanciPy supports 13 styles, all drawn from Unicode blocks that provide
complete A-Za-z coverage. Most live in the **Mathematical Alphanumeric
Symbols** block (U+1D400–U+1D7FF); circled and parenthesised variants use the
**Enclosed Alphanumerics** block (U+2460–U+24FF, U+1F110–U+1F12F); wide text
uses **Fullwidth Latin** (U+FF21–U+FF5A).

## How the mapping works

Each style defines a starting code-point for its styled 'A' and 'a'. Every
other letter is computed arithmetically:

```
styled_codepoint = ascii_codepoint + (style_A_codepoint − ord('A'))
```

Accented Latin characters are handled via **NFD decomposition**: the base
letter shifts, while combining marks (´, ̧, ̈, …) pass through unchanged;
**NFC recomposition** then rebuilds the accented glyph.

## Style table

| Code   | Name              | Sample uppercase                                     | Sample lowercase                                     |
| ------ | ----------------- | ---------------------------------------------------- | ---------------------------------------------------- |
| `dflt` | Default           | ABCDEFGHIJKLMNOPQRSTUVWXYZ                           | abcdefghijklmnopqrstuvwxyz                           |
| `mono` | 𝙼𝚘𝚗𝚘𝚜𝚙𝚊𝚌𝚎         | 𝙰𝙱𝙲𝙳𝙴𝙵𝙶𝙷𝙸𝙹𝙺𝙻𝙼𝙽𝙾𝙿𝚀𝚁𝚂𝚃𝚄𝚅𝚆𝚇𝚈𝚉                           | 𝚊𝚋𝚌𝚍𝚎𝚏𝚐𝚑𝚒𝚓𝚔𝚕𝚖𝚗𝚘𝚙𝚚𝚛𝚜𝚝𝚞𝚟𝚠𝚡𝚢𝚣                           |
| `bold` | 𝐒𝐞𝐫𝐢𝐟 𝐁𝐨𝐥𝐝        | 𝐀𝐁𝐂𝐃𝐄𝐅𝐆𝐇𝐈𝐉𝐊𝐋𝐌𝐍𝐎𝐏𝐐𝐑𝐒𝐓𝐔𝐕𝐖𝐗𝐘𝐙                           | 𝐚𝐛𝐜𝐝𝐞𝐟𝐠𝐡𝐢𝐣𝐤𝐥𝐦𝐧𝐨𝐩𝐪𝐫𝐬𝐭𝐮𝐯𝐰𝐱𝐲𝐳                           |
| `bdit` | 𝑺𝒆𝒓𝒊𝒇 𝑩𝒐𝒍𝒅 𝑰𝒕𝒂𝒍𝒊𝒄 | 𝑨𝑩𝑪𝑫𝑬𝑭𝑮𝑯𝑰𝑱𝑲𝑳𝑴𝑵𝑶𝑷𝑸𝑹𝑺𝑻𝑼𝑽𝑾𝑿𝒀𝒁                           | 𝒂𝒃𝒄𝒅𝒆𝒇𝒈𝒉𝒊𝒋𝒌𝒍𝒎𝒏𝒐𝒑𝒒𝒓𝒔𝒕𝒖𝒗𝒘𝒙𝒚𝒛                           |
| `sans` | 𝖲𝖺𝗇𝗌              | 𝖠𝖡𝖢𝖣𝖤𝖥𝖦𝖧𝖨𝖩𝖪𝖫𝖬𝖭𝖮𝖯𝖰𝖱𝖲𝖳𝖴𝖵𝖶𝖷𝖸𝖹                           | 𝖺𝖻𝖼𝖽𝖾𝖿𝗀𝗁𝗂𝗃𝗄𝗅𝗆𝗇𝗈𝗉𝗊𝗋𝗌𝗍𝗎𝗏𝗐𝗑𝗒𝗓                           |
| `snbd` | 𝗦𝗮𝗻𝘀 𝗕𝗼𝗹𝗱         | 𝗔𝗕𝗖𝗗𝗘𝗙𝗚𝗛𝗜𝗝𝗞𝗟𝗠𝗡𝗢𝗣𝗤𝗥𝗦𝗧𝗨𝗩𝗪𝗫𝗬𝗭                           | 𝗮𝗯𝗰𝗱𝗲𝗳𝗴𝗵𝗶𝗷𝗸𝗹𝗺𝗻𝗼𝗽𝗾𝗿𝘀𝘁𝘂𝘃𝘄𝘅𝘆𝘇                           |
| `snit` | 𝘚𝘢𝘯𝘴 𝘐𝘵𝘢𝘭𝘪𝘤       | 𝘈𝘉𝘊𝘋𝘌𝘍𝘎𝘏𝘐𝘑𝘒𝘓𝘔𝘕𝘖𝘗𝘘𝘙𝘚𝘛𝘜𝘝𝘞𝘟𝘠𝘡                           | 𝘢𝘣𝘤𝘥𝘦𝘧𝘨𝘩𝘪𝘫𝘬𝘭𝘮𝘯𝘰𝘱𝘲𝘳𝘴𝘵𝘶𝘷𝘸𝘹𝘺𝘻                           |
| `snbi` | 𝙎𝙖𝙣𝙨 𝘽𝙤𝙡𝙙 𝙄𝙩𝙖𝙡𝙞𝙘  | 𝘼𝘽𝘾𝘿𝙀𝙁𝙂𝙃𝙄𝙅𝙆𝙇𝙈𝙉𝙊𝙋𝙌𝙍𝙎𝙏𝙐𝙑𝙒𝙓𝙔𝙕                           | 𝙖𝙗𝙘𝙙𝙚𝙛𝙜𝙝𝙞𝙟𝙠𝙡𝙢𝙣𝙤𝙥𝙦𝙧𝙨𝙩𝙪𝙫𝙬𝙭𝙮𝙯                           |
| `scrb` | 𝓢𝓬𝓻𝓲𝓹𝓽 𝓑𝓸𝓵𝓭       | 𝓐𝓑𝓒𝓓𝓔𝓕𝓖𝓗𝓘𝓙𝓚𝓛𝓜𝓝𝓞𝓟𝓠𝓡𝓢𝓣𝓤𝓥𝓦𝓧𝓨𝓩                           | 𝓪𝓫𝓬𝓭𝓮𝓯𝓰𝓱𝓲𝓳𝓴𝓵𝓶𝓷𝓸𝓹𝓺𝓻𝓼𝓽𝓾𝓿𝔀𝔁𝔂𝔃                           |
| `frak` | 𝕱𝖗𝖆𝖐𝖙𝖚𝖗 𝕭𝖔𝖑𝖉      | 𝕬𝕭𝕮𝕯𝕰𝕱𝕲𝕳𝕴𝕵𝕶𝕷𝕸𝕹𝕺𝕻𝕼𝕽𝕾𝕿𝖀𝖁𝖂𝖃𝖄𝖅                           | 𝖆𝖇𝖈𝖉𝖊𝖋𝖌𝖍𝖎𝖏𝖐𝖑𝖒𝖓𝖔𝖕𝖖𝖗𝖘𝖙𝖚𝖛𝖜𝖝𝖞𝖟                           |
| `parn` | 🄟⒜⒭⒠⒩⒮            | 🄐🄑🄒🄓🄔🄕🄖🄗🄘🄙🄚🄛🄜🄝🄞🄟🄠🄡🄢🄣🄤🄥🄦🄧🄨🄩                           | ⒜⒝⒞⒟⒠⒡⒢⒣⒤⒥⒦⒧⒨⒩⒪⒫⒬⒭⒮⒯⒰⒱⒲⒳⒴⒵                           |
| `circ` | Ⓒⓘⓡⓒⓛⓔⓓ           | ⒶⒷⒸⒹⒺⒻⒼⒽⒾⒿⓀⓁⓂⓃⓄⓅⓆⓇⓈⓉⓊⓋⓌⓍⓎⓏ                           | ⓐⓑⓒⓓⓔⓕⓖⓗⓘⓙⓚⓛⓜⓝⓞⓟⓠⓡⓢⓣⓤⓥⓦⓧⓨⓩ                           |
| `wide` | Ｗｉｄｅ          | ＡＢＣＤＥＦＧＨＩＪＫＬＭＮＯＰＱＲＳＴＵＶＷＸＹＺ | ａｂｃｄｅｆｇｈｉｊｋｌｍｎｏｐｑｒｓｔｕｖｗｘｙｚ |

## Unicode blocks used

| Block                             | Range           | Styles                                               |
| --------------------------------- | --------------- | ---------------------------------------------------- |
| Mathematical Alphanumeric Symbols | U+1D400–U+1D7FF | mono, bold, bdit, sans, snbd, snit, snbi, scrb, frak |
| Enclosed Alphanumeric Supplement  | U+1F110–U+1F12F | parn (uppercase)                                     |
| Enclosed Alphanumerics            | U+2460–U+24FF   | parn (lowercase), circ                               |
| Fullwidth Latin                   | U+FF21–U+FF5A   | wide                                                 |

## Known limitations

- Only **English letters A-Za-z** are styled; digits, punctuation, and
  characters from other scripts pass through unchanged.
- **Not all platforms** render every style correctly — older Android and Windows
  versions may show boxes for Mathematical Alphanumeric Symbols.
- Styled text is **not searchable**: search engines index the Unicode code-points,
  not the visual glyphs.
- **Screen readers** may read styled characters letter-by-letter, phonetically
  mispronounce them, or skip them entirely.
