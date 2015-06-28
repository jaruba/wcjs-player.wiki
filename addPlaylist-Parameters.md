### Demo Usage

    player.addPlaylist({
        url: "http://archive.org/download/popeye_patriotic_popeye/popeye_patriotic_popeye.ogv",
        vlcArgs: [...]
    });

- [more code examples](https://github.com/jaruba/wcjs-player/wiki/Code-Examples#creating-a-playlist)

### Parameters

``url`` - string, video path or url

``title`` - string, set a custom title for the playlist item

``vlcArgs`` - array, passes arguments to VLC [see list](https://wiki.videolan.org/VLC_command-line_help)

``subtitles`` - object containing language and external subtitle link (supported formats: SRT, SUB, WebVTT)

Example for ``subtitles`` parameter

    player.addPlaylist({
        url: "http://archive.org/download/CartoonClassics/Krazy_Kat_-_Keeping_Up_With_Krazy.mp4",
        subtitles: {
            "Hungarian": "http://my.subtitle.server/hungarian.srt",
            "Polish": "http://my.subtitle.server/polish.sub"
        }
    });