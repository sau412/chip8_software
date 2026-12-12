# Description
My CHIP-8 software and experiments. Alas, too late for octojams.

# Common 
* Classic Chip-8 only (at least for now)
* Chip-8 keys are 123С/456D/789E/A0BF usually controls by keyboard 1234/QWER/ASDF/ZXCV
* Controls with 5789 (keyboard WASD) if four directions present
* Control with all 16 keys if 4x4 grid present
* I tried to make games that blinks less and quirks-independent
* It compiles and works with Octo IDE and works with my ESP32 CYD PDA https://github.com/sau412/esp32_cyd_pda

# Short description
## Games
* Slot machine (by me) - press any key to stop, different results present. Try to catch jackpot
* Slot machine (by gemini) - same, but with scoring
* Racing (by gemini) - like brick game racing, but horizontal, 5 up, 8 down
* Tetris (by claude) - classic tetris (5789 controls)
* Pentix (by claude) - tetris with pentamino figures (5789 controls)
* Guess Morse code (by me) - hear morse code, press the correct key
* Whack-a-mole (by me) - press a keys to get red of the moles
* Magic ball (by gemini) - magic 8 ball simulator
* Reaction speed test (by me) - check your reaction
* Toggle puzzle (by me) - toggling one element also toggles line and row (full keypad controls)
* Lights off (by me) - toggling one element also toggles nearby elements (full keypad controls)
* Knight move - pass all 64 squares of a chessboard with a knight (23 up, 47 left, 0B down, DE right, F restart)
* Eight queens - set eight queens on a chessboard without threats each other (5789 controls, F restart)

## Utilites
* Paint (by me) - paint images, 5789 move, 1234 - diffent brush width
* Life (by me) - life cellular automaton (rule B3/S23). Better with 1000 instructions per frame
* Morse keyboard (by me) - beep morse code of the key
* Counter (by me) - count any key presses, V to reset. Counts up to 25599

## Demos
* Static noise (by me) - static noise like on analog TV
