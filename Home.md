# gdxsv wiki

Feel free to use it for personal surveys, summarizing survey results, etc.

Issues can be used for specific work or investigations that require cooperation.

## PCSX2 customized for gdxsv development
This is not for playing games, but for developing gdxsv.
We will need another solution to play the game.

- https://github.com/inada-s/pcsx2/tree/gdxsv-dev
- https://github.com/inada-s/pcsx2/blob/gdxsv-dev/pcsx2/gui/Debugger/GundamDXDebug.cpp

Features:
### GdxBP CustomBreakPoint
- Set some pairs of r59000 address and C++ function on pcsx2 source.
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