# Adaptive mode
The Potatix ​​Engine adapts to its opponent and adjusts its search accordingly. \
This wiki page describes the proper use of adaptive mode.


For adaptive mode to work properly, the GUI must pass the current position with the `position startpos moves <move> <move> ... ` command, and reset the engine with the `ucinewgame` command before each new position, independent of the last one.

Adaptive mode can be turned on and off with the `setoption name AdaptiveMode value <true/false>` command.