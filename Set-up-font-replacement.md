## Setup
* Ensure that [modding](https://github.com/Soreepeong/XivAlexander/wiki/Modding) works.
* Drag a file from FontConfig folder into XivAlexander control window.
  * Or, if it doesn't work, specify font preset file in `Modding > Change Font` menu.
  * XivAlexander will generate replacement fonts on game restart, if it does not contain any errors, and all fonts and files required are present.

## Customizing
* Take a look at [here](https://github.com/Soreepeong/XivAlexander/tree/main/StaticData/FontConfig) to make your own font configuration. You can use JSON editors supporting schema files with [`fontconfig.schema.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/fontconfig.schema.json)
* You will want to give at least 1 pixel of gap between glyphs, or you might see strange artifacts in game. It is set to 1px by default, so you shouldn't have to touch this configuration.

## Troubleshooting
Currently, nothing will happen visibly when the game launches, if font generation failed. Instead, it will leave logs into the logging window. The logs currently aren't very helpful, but if you see JSON related messages, try to validate against the provided `fontconfig.schema.json`. Also, make sure you have the fonts specified in the font preset file installed (Source Han Sans K and Source Han Sans SC for provided examples), and did change game installation paths in the font preset files.

## Notes
* It will consume as much cpu as possible to generate font files. Also, it will probably use a lot of memory (up to 300MB for texture files)
   * Once generated, it won't have to regenerate until either game updates or you change the configuration.
(https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/fontconfig.schema.json).
* By default, font texture files are in 1024x1024 (ARGB4444). The game will accept up to 4096x4096 (ARGB8888), which gives you up to quadruple the space to place glyph bitmaps, in higher quality. Note that this will make the game use much more GPU memory (up to 8x)
* Do **NOT** redistributed the generated TTMPL/D files from this feature. You probably do not have license to redistribute the fonts used.

## Notes for Chinese(中国語) and Korean(한국어) speakers
* If you have clients of multiple regions installed, use [`Mix.JpKr.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/Mix.JpKr.json), [`Mix.JpCn.json` (Untested, sorry!)](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/Mix.JpCn.json), or [`Mix.JpKrCn.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/Mix.JpKrCn.json), but make sure you change the game installation path specified in those files, if you are only interested in making Chinese or Korean characters show up in international client, or make Japanese text show up in Chinese and Korean clients.
* Download `Language Specific OTFs Korean (한국어)` and `Language Specific OTFs Simplified Chinese (简体中文)` from [Source Han Sans GitHub release page](https://github.com/adobe-fonts/source-han-sans/releases), otherwise above files will **not work**.

## Notes on example font preset files
* You probably don't have `Gulim` or `Gungsuh` fonts installed if you don't have Korean IME on, so try out [`International.ComicSans.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/International.ComicSans.json) instead.
* This means you can chat in your native language which might not be supported by the game (all languages using characters that isn't used in Japanese, latin-based languages, and Japanese subset of Chinese characters. [`International.WithMinimalHangul.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/International.WithMinimalHangul.json) is provided as an example, which will add support on some subset of Korean characters to the game.

## 기존 한글 표시 패치 사용중이었을 시
* 기존의 한글 표시 패치(`dinput8.dll` 교체, `fk.7z`라는 이름으로 배포됨)를 이용하고 있었을 경우, 이 서체 변경 기능을 이용하려면 기존 파일을 삭제해야 합니다. 본고딕(Source Han Sans K)이 설치되어 있어야 하니, [공식 배포 페이지](https://github.com/adobe-fonts/source-han-sans/releases)에서 `Language Specific OTFs Korean (한국어)` 항목을 받아 설치해 주세요.
![image](https://user-images.githubusercontent.com/3614868/132990865-9a1cc40d-da61-465a-a078-09d664cb4b9c.png)