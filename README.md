# Show CJK Glyphs Plus

**Show CJK Glyphs +** adds Chinese, Japanese, Korean, Cyrillic, and other supported glyphs to Warhammer 40,000: Darktide without changing the selected game language.

It is a maintained and expanded continuation of the original [Show CJK Glyphs](https://www.nexusmods.com/warhammer40kdarktide/mods/149) mod by [unifyh](https://www.nexusmods.com/warhammer40kdarktide/users/113246298).

> [!NOTE]
> This is a separate continuation, published with the original author's permission. It is not an official update to the original mod.

## Features

- Adds Darktide's bundled Simplified Chinese font as a fallback.
- Adds Darktide's bundled Traditional Chinese font as a fallback.
- Adds Darktide's bundled Japanese font as a fallback.
- Adds Darktide's bundled Korean font as a fallback.
- Preserves the active game's locale-specific font fallbacks.
- Improves support for Cyrillic text, including mission-board content.
- Supports configurable CJK fallback priority.
- Reapplies the extended fallback configuration when Darktide rebuilds its font definitions.
- Works with both CJK and non-CJK game languages.

This can improve the display of:

- Player names
- Chat messages
- Mission names and descriptions
- Mission-board content
- Modded localization strings
- Other UI text containing supported characters

## How it works

Darktide includes several fonts for its supported languages, but its normal font fallback configuration does not always combine them.

Show CJK Glyphs + extends the active locale's existing fallback lists with the game's bundled Chinese, Japanese, and Korean fonts. Unlike the original implementation, it keeps locale-specific serif, sans-serif, and exact font overrides instead of replacing them.

The mod does not install external fonts and does not change the selected game language.

## Requirements

- [Warhammer 40,000: Darktide](https://store.steampowered.com/app/1361210/Warhammer_40000_Darktide/)
- [Darktide Mod Framework](https://www.nexusmods.com/warhammer40kdarktide/mods/8)
- [Darktide Mod Loader](https://www.nexusmods.com/warhammer40kdarktide/mods/19)

The maintained version supports Darktide 1.14.x. It was checked on game builds `1.14.0-b837429` (1.14.0) and `1.14.0-b839638` (the 1.14.1 hotfix):

- The game font code the mod hooks is unchanged from 1.12.x through 1.14.1.
- A script test that runs the game's own font code with the mod passes on 1.12.5, 1.13.4, 1.14.0 and 1.14.1.
- In English-language game sessions on both builds, the mod loads and hooks the font manager without errors.
- Version 2.1.2 was tested in game on 1.14.1:
  - In English, the fallback fonts are applied and Chinese characters in player names render. Switching the mod off and on, changing the priorities and reloading mods in the hub work without errors.
  - In Japanese, the game's Japanese fonts stay first, and starting with the mod disabled leaves the game's own fonts unchanged.

It has not yet been tested in game with a Chinese, Korean or Russian game language.

## Installation

1. Install Darktide Mod Framework and Darktide Mod Loader.
2. Download Show CJK Glyphs +.
3. Extract the mod folder into:

   ```text
   Warhammer 40,000 DARKTIDE/mods/
   ```

4. Add the mod folder name to:

   ```text
   Warhammer 40,000 DARKTIDE/mods/mod_load_order.txt
   ```

5. Start the game.

The resulting structure should look similar to:

```text
Warhammer 40,000 DARKTIDE/
└── mods/
    ├── dmf/
    ├── ShowCnJaKoGlyphsPlus/
    │   ├── scripts/
    │   │   └── mods/ 
    │   │       └── ShowCnJaKoGlyphsPlus/ 
    │   │           ├── ShowCnJaKoGlyphsPlus.lua
    │   │           ├── ShowCnJaKoGlyphsPlus_data.lua
    │   │           └── ShowCnJaKoGlyphsPlus_localization.lua
    │   ├── ShowCnJaKoGlyphsPlus.mod
    │   └── info.json
    └── mod_load_order.txt
```

## Configuration

Open the Darktide mod settings menu and select **Show CJK Glyphs +**.

The fallback priority can be configured for:

- Simplified Chinese
- Traditional Chinese
- Japanese
- Korean

Fonts with a higher configured priority are checked earlier in the fallback chain, with two exceptions:

- The active game's native locale fonts always come first. For example, with Traditional Chinese as the game language, the game's Traditional and Simplified Chinese fonts stay ahead of the Japanese and Korean fonts, whatever the priorities say.
- Languages with the same priority keep the default order: Simplified Chinese, Traditional Chinese, Japanese, Korean. To move a language ahead of another, give it a strictly higher priority. For example, setting Korean to 1.0 while Simplified Chinese stays at its default of 1.0 still leaves Simplified Chinese first; lower Simplified Chinese to 0.9 to put Korean first.

## Compatibility

Show CJK Glyphs + is intended to work with both CJK and non-CJK game languages.

It should preserve locale-specific fonts such as the Russian Cyrillic fallbacks while adding the configured CJK fonts afterward.

Other mods that replace or rebuild Darktide's font definitions may affect the final fallback order. When reporting a compatibility issue, include the names of all installed font, localization, UI, and settings-related mods.

## Limitations

Some characters may still appear as empty squares or missing-glyph symbols.

This happens when a character is not included in any compatible font packaged with Darktide. The mod only exposes fonts already shipped with the game and does not add arbitrary system or third-party fonts.

The exact appearance of a character depends on which fallback font contains it and where that font appears in the configured priority order.

## Reporting issues

Please report problems through the repository's issue tracker:

- [GitHub issues](https://github.com/LucLeto/darktide-mods-show-cjk-glyphs-plus/issues)

Include the following information:

- Darktide version
- Darktide Mod Framework version
- Show CJK Glyphs + version
- Selected game language
- The affected text or character
- Where the issue appears, for example the mission board, chat, or player names
- Relevant screenshots
- Other installed font, localization, or UI mods
- The relevant section of `console_logs`

## Development

Source code:

- [GitHub repository](https://github.com/LucLeto/darktide-mods-show-cjk-glyphs-plus)

Contributions and tested compatibility reports are welcome.

When changing the font integration, verify at least the following scenarios:

- Russian locale with Cyrillic mission-board text
- English locale with Cyrillic text
- English locale with Simplified Chinese text
- English locale with Traditional Chinese text
- English locale with Japanese text
- English locale with Korean text
- Russian locale with mixed Cyrillic and CJK text
- Chinese, Japanese or Korean game language with the mod saved as disabled
- Changing the fallback priority while the game is running
- Reopening the mission board
- Reloading or disabling the mod

## Credits

### Original mod

Show CJK Glyphs + is based on the original [Show CJK Glyphs](https://www.nexusmods.com/warhammer40kdarktide/mods/149) mod created by [unifyh](https://www.nexusmods.com/warhammer40kdarktide/users/113246298).

The original author gave [permission](https://github.com/unifyh/show_cjk_glyphs/issues/2#issuecomment-5092419492) to:

- Build upon or replace the original implementation
- Publish the continuation as a separate mod
- Reuse the original thumbnail and banner with modifications
- Participate in the Nexus Mods Donation Points program without a required split

The maintained continuation uses a distinct name and modified page artwork to avoid confusion with the original release.

Thank you to unifyh for creating the original mod and allowing the community to continue the project.

### Darktide modding community

Thanks to:

- The Darktide Mod Framework maintainers and contributors
- The Darktide Mod Loader maintainers
- The Darktide modding community
- Users who report missing glyphs and compatibility problems

## Permissions

Permission to continue the original project and reuse modified versions of its page artwork was granted publicly by the original author.

This permission applies to Show CJK Glyphs + as a separate maintained continuation. It does not imply ownership of the original project or its Nexus Mods page.

Third-party contributors retain rights to their own contributions according to the repository's license and contribution history.

## License

See [LICENSE](LICENSE) for the source-code license used by this repository.

Darktide, Warhammer 40,000, and related names and assets are trademarks or property of their respective owners. This project is an unofficial community mod and is not affiliated with or endorsed by Fatshark or Games Workshop.

## Links

- [Show CJK Glyphs + on Nexus Mods](https://www.nexusmods.com/warhammer40kdarktide/mods/1113)
- [Source code](https://github.com/LucLeto/darktide-mods-show-cjk-glyphs-plus)
- [Issue tracker](https://github.com/LucLeto/darktide-mods-show-cjk-glyphs-plus/issues)
- [Original Show CJK Glyphs mod](https://www.nexusmods.com/warhammer40kdarktide/mods/149)
- [Original author, unifyh](https://www.nexusmods.com/warhammer40kdarktide/users/113246298)