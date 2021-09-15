## Prerequisites
* You need to have resource override turned on. Click [here](https://github.com/Soreepeong/XivAlexander/wiki/Set-up-resource-override-(apply-mods)) for details.

## Setup
* Specify path to font preset in `OverrideFontConfig` in runtime configuration file.

## Notes
* XivAlexander currently will generate font texture files every time the game is turned on. This will be addressed in later release.
* It will consume as much cpu as possible to generate font files. Also, it will probably use a lot of memory (up to 300MB for texture files)
* Take a look at [here](https://github.com/Soreepeong/XivAlexander/tree/main/StaticData/FontConfig) to make your own font configuration. You can use JSON editors supporting schema files with [`fontconfig.schema.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/fontconfig.schema.json).
* You probably don't have `Gulim` or `Gungsuh` fonts installed if you don't have Korean IME on, so try out [`International.ComicSans.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/International.ComicSans.json) instead.
* This means you can chat in your native language which might not be supported by the game (all languages using characters that isn't used in Japanese, latin-based languages, and Japanese subset of Chinese characters. [`International.WithMinimalHangul.json`](https://github.com/Soreepeong/XivAlexander/blob/main/StaticData/FontConfig/International.WithMinimalHangul.json) is provided as an example, which will add support on some subset of Korean characters to the game.

## 기존 한글 표시 패치 사용중이었을 시
* Get Source Han Sans K at . Pick `Language Specific OTFs Korean (한국어)`
* 기존의 한글 표시 패치(`dinput8.dll` 교체, 'fk.7z'라는 이름으로 배포됨)를 이용하고 있었을 경우, 이 서체 변경 기능을 이용하려면 기존 파일을 삭제해야 합니다. `본고딕`(Source Han Sans K)이 설치되어 있어야 하니, [공식 배포 페이지](https://github.com/adobe-fonts/source-han-sans/releases)에서 받아 설치해 주세요.
![image](https://user-images.githubusercontent.com/3614868/132990865-9a1cc40d-da61-465a-a078-09d664cb4b9c.png)