# gdxsv wiki

Feel free to use it for personal surveys, summarizing survey results, etc.

Issues can be used for specific work or investigations that require cooperation.

cloudskew
https://app.cloudskew.com/editor/69d47384-c31f-436f-b2e5-781fb0ba56f4

### Development

Recommended developer environments.
#### Windows
- Visual Studio Community 2019 (for pcsx2)
- Visual Studio Code
- [MinGW x86_64-7.2.0-posix-seh-rt_v5-rev1](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/mingw-builds/7.2.0/threads-posix/seh/) (for flycast)
- Go 1.9 for windows
- Git bash
- make on Git bash https://sourceforge.net/projects/ezwinports/files/make-4.3-without-guile-w32-bin.zip/download
- tdm64-gcc-9.2.0.exe https://jmeubank.github.io/tdm-gcc/


## Build & Run gdxsv
1. `git clone` this repository
1. `go get -u -a golang.org/x/tools/cmd/stringer`
1. run `make` then bin/gdxsv is generated. (cgo required)
1. run `./bin/gdxsv initdb` then `gdxsv.db` is generated.
1. edit `build_run.sh` to fix server address. (optional. dont edit port number.)
1. run `build_run.sh`

## flycast customized for gdxsv development
Update submodule or clone flycast gdxsv-dev branch.

1. `git submodule init`
1. `git submodule update`

[build.bat](https://github.com/inada-s/flycast/blob/gdxsv-dev/build.bat) is good for local build. this is based on  appveyor.yml

## Connect to local server (DC version)

Currently, patchs are required for the game image to rewrite the server address.
Edit `dcpatch/patch.go` to your local address, and run it to rewrite track03.bin.

Start Flycast and it should connect to your local server.
1. Select 「通信対戦」 menu
1. Input PILOT NAME and go on to next menu.
1. Select 「登録情報変更」
1. Fill with dummy user info and hit 「次のページ」 > 「進む」
1. Input HN and hit 「登録」


## PCSX2 customized for gdxsv development
This is not for playing games, but for developing gdxsv.
We will need another solution to play the game.

- https://github.com/inada-s/pcsx2/tree/gdxsv-dev
- https://github.com/inada-s/pcsx2/blob/gdxsv-dev/pcsx2/gui/Debugger/GundamDXDebug.cpp

Features:
### GdxBP CustomBreakPoint
- Set some pairs of r5900 address and C++ function on pcsx2 source.
- These breakpoints are set after the game startup.
- When the pc reaches a specific address, execution is stopped.
- Call stack (with label) are printed on emuLog.txt
- Then the registered function is called.
- The game is automatically restarted.

In this function, we can read/write memory and registers. This allows us to replace in-game function dynamically.

Note that you may unintentionally resume when using regular breakpoints.

### Modem Replacement
Using CustomBreakPoint, Skip modem recognition and PPP connection, and use winsock to communicate when functions related to Tcp sockets are called.

The implementation is quite unreasonable.

## Connect to local server (PS2 version)

Run pcsx2 customized version. The patch `1187BBDF.pnach` will be automatically loaded after game iso launched.

1. Select 「通信対戦」 menu
1. Input PILOT NAME
1. Select 「モデムの認識」menu (A patch enable you to move network menu)
1. Select 「登録情報変更」
1. 「次のページ」 > 「進む」
1. Input HN and hit 「登録」


