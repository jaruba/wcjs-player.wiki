### Demo usage

    player.addPlayer({ multiscreen: 1, vlcArgs: ["--network-caching=30000"] });

- [more code examples](https://github.com/jaruba/wcjs-player/wiki/Code-Examples#initialization)
- [demo app of single player](https://github.com/jaruba/node-vlcPlayer-demo)

### Parameters

``wcjs`` - **mandatory** pass an external `wcjs` object (this is optional, if not set, it will create a `wcjs` object)

``autoplay`` - boolean, video will start playback automatically. default is ``false``

``mute`` - boolean, playback will start muted. default is ``false``

``loop`` - boolean, replay the video(s) on end. default is ``false``

``allowFullscreen`` - boolean, if fullscreen is allowed. default is ``true``

``multiscreen`` - boolean, defaults to ``false``, [see multiscreen demo](https://github.com/jaruba/node-vlc-multiscreen/)

``buffer`` - int, specifies the caching value (in milliseconds) for network resources. (also known as buffering cache)

``titleBar`` - string, specifies when and if the Title Bar should be visible. (default value is "fullscreen", possible values can be "fullscreen", "minimized", "both" or "none")

``vlcArgs`` - array, passes arguments to VLC [see list](https://wiki.videolan.org/VLC_command-line_help)

``wcjsRendererOptions`` - object of parameters for [wcjs-renderer](https://github.com/Magics-Group/wcjs-renderer)