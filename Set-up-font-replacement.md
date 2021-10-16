* [한국어로 보기 (Read this page in Korean)](https://github.com/Soreepeong/XivAlexander/wiki/%ED%8F%B0%ED%8A%B8-%EA%B5%90%EC%B2%B4-%EC%84%A4%EC%A0%95)

## Setup
* Turn on `Modding > Enable`. For more information, refer to [modding](https://github.com/Soreepeong/XivAlexander/wiki/Modding).
* Drag a file from `FontConfig` folder into XivAlexander control window.
  * Or, if it doesn't work, specify font preset file in `Modding > Change Font` menu.
  * XivAlexander will generate replacement fonts on game restart. It will ask you to install specific fonts if required.
* `Mix.JpCn.json`, `Mix.JpKr.json`, `Mix.JpKrCn.json` requires corresponding region's game client to be installed along with the international client. Use `SourceHanSansK.json` for Korean text, and `SourceHanSansSC.json` for Chinese text, if you don't have those game clients installed.

## Customizing
* Take a look at [here](https://github.com/Soreepeong/XivAlexander/tree/main/StaticData/FontConfig) to make your own font configuration. You can use JSON editors supporting schema files with [`fontconfig.schema.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/fontconfig.schema.json)
* You will want to give at least 1 pixel of gap between glyphs, or you might see strange artifacts in game. It is set to 1px by default, so you shouldn't have to touch this configuration.

## Notes
* It will consume as much CPU as possible to generate font files. Also, it will probably use a lot of memory (up to 300MB for texture files)
   * Once generated, it won't have to regenerate until either game updates or you change the configuration.
(https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/fontconfig.schema.json).
* By default, font texture files are in 1024x1024 (ARGB4444). The game will accept up to 4096x4096 (ARGB8888), which gives you up to 16x the space to place glyph bitmaps, in higher quality. Note that this will make the game use much more GPU memory (up to 32x)
* Do **NOT** redistributed the generated TTMPL/D files from this feature. You probably do not have license to redistribute the fonts used.

## Notes on example font preset files
* You probably don't have `Gulim` or `Gungsuh` fonts installed if you don't have Korean IME on, so try out [`International.ComicSans.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/International.ComicSans.json) instead.
* This means you can chat in your native language which might not be supported by the game (all languages using characters that isn't used in Japanese, latin-based languages, and Japanese subset of Chinese characters. [`SourceHanSansK.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/SourceHanSansK.json) and [`SourceHanSansSC.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/SourceHanSansSC.json) are provided as an example, which will add support on some subset of Korean characters to the game.
