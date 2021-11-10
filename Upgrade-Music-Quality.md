## Prerequisite
* You need original soundtrack discs.
  * Buy discs from Amazon Japan:
    * [Before Meteor](https://www.amazon.co.jp/dp/B00D1B8WY6/): Contains musics from XIV 1.0 and some musics in current release.
    * [A Realm Reborn](https://www.amazon.co.jp/dp/B00I3LHM2M/): Contains musics from 2.0 to 2.1.
    * [Before The Fall](https://www.amazon.co.jp/dp/B010EB1KL2/): Contains musics from 2.2 to 2.5.
    * [Heavensward](https://www.amazon.co.jp/dp/B018RSCA6I/): Contains musics from 3.0 to 3.1.
    * [The Far Edge Of Fate](https://www.amazon.co.jp/dp/B06XRQCZX9/): Contains musics from 3.2 to 3.5.
    * [Stormblood](https://www.amazon.co.jp/dp/B07CZZJ24B/): Contains musics from 4.0 to 4.3.
    * [Shadowbringers](https://www.amazon.co.jp/dp/B07Y62NCNX/): Contains musics from 4.4 to 5.1.
    * [Death Unto Dawn](https://www.amazon.co.jp/dp/B097XB7DD6/): Contains musics from 5.2 to 5.5.
    * [Monster Hunter World](https://www.amazon.co.jp/dp/B077RLLKW5/): Contains musics used in collaboration event with Monster Hunter World.
* Decrypt the m2ts files in discs using [MakeMKV](http://www.makemkv.com/) ([free beta version license key](https://www.makemkv.com/forum2/viewtopic.php?f=5&t=1053)), [AnyDVD HD](https://www.redfox.bz/anydvdhd.html), or [Passkey for Blu-ray](https://www.dvdfab.cn/passkey-for-blu-ray.htm).
  * MP3 files obtainable from archive files in MP3DATA folder works too, but it might have different loop points, resulting in stutter on music loop.
* You need 10GB of disk space on the disk containing your Windows user profile.
* You need to have FFmpeg installed. Download from [FFmpeg official website](https://ffmpeg.org/download.html).
  * Click on Windows logo (the big blue button with 4 squares), and pick any of the items in the list. Both `gyan.dev` or `BtbN` works fine.
  * Download `ffmpeg-git-full.7z` or `ffmpeg-N-......-win64-gpl.zip`.
  * Extract `ffmpeg.exe` and `ffprobe.exe` into XivAlexander installation directory at `%LOCALAPPDATA%\XivAlexander`. If you're using it without installation, you can extract those files into where `XivAlexander32/64.dll` are.
  * XivAlexander will confirm that FFmpeg is indeed installed when it needs to, and ask you to install it if FFmpeg is not found.

## Setup
* Turn on `Modding > Enable`. For more information, refer to [modding](https://github.com/Soreepeong/XivAlexander/wiki/Modding).
* Drag files to use from `MusicImportConfig` folder into XivAlexander control window.
  * Or, if it doesn't work, specify font preset file from `Modding > Upgrade Music Quality > Import Rules` menu.
* In the bottom section of `Modding > Upgrade Music Quality`, specify directories containing respective media files.
  * For example, for A Realm Reborn, click on `Modding > Upgrade Music Quality > A Realm Reborn > Add Directories`, and pick the directories containing files copied from A Realm Reborn Original Soundtrack blu-ray discs.
  * The file names can contain any of the following:
    * Original M2TS file names (`00000` to `00118`)
    * MP3 file names (`ARR_FFXIV_001` to `ARR_FFXIV_119`)
    * Track names in English (`Prelude - Rebirth` to `Calamity Unbound`)
    * Track names in Japanese (`プレリュード　～再誕の煌めき～` to `試練を超える力`)
* Click `Modding > Upgrade Music Quality > Generate Music Files` to actually encode the music files into the format the game can use.
  * With the exception of `In the Arms of Althyk` (the music played on game exit/logout from inn) which is encoded in 16-bit lossless PCM format, all musics are encoded as 16-bit OGG vorbis files (maximum quality).
  * This will use a lot of CPU and may take a while. It will slow your computer down until encoding finishes, so don't try to play the game while encoding is in progress.

## Notes
* Do **NOT** redistribute the generated `.scd` files from this feature. It is in violation of copyright laws completely equally with sharing music files online.
* You can check out the encoded `.scd` files using [vgmstream](https://github.com/vgmstream/vgmstream).