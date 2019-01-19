# Namco's WSG

Registers: frequency, volume, waveform

Pacman Waveforms (WF_pacman):
![WF_pacman](https://github.com/gcielniak/ChipSynth/blob/master/images/waveform_pacman.png)

Adders:
The sound chip consists of 3 voices which are implemented as 16/20-bit adders pointing an index to a wavetable.

Pacman's memory map:

| address   | description |
| ---       | --- |
| 5001      | sound enable |
| 5040-5044 | voice 1 accumulator (20-bit, hardware access only) |
| 5045      | voice 1 waveform |
| 5046-5049 | voice 2 accumulator (16-bit, hardware access only) |
| 504A      | voice 2 waveform |
| 504B-504E | voice 3 accumulator (16-bit, hardware access only) |
| 504F      | voice 3 waveform |
| 5050-5054 | voice 1 frequency |
| 5055      | voice 1 volume |
| 5056-5059 | voice 2 frequency |
| 505A      | voice 2 volume |
| 505B-505E | voice 3 frequency  |
| 505F      | voice 3 volume |

All addresses store only lower 4-bits (nibble), 

# Pacman

## Supported games
 - Puck Man by Namco, SD_pacman, WF_pacman
 - Pac-Man Plus, same sound as in Puck Man
 - Ms. Pac-Man, SD_pacman, WF_pacman
 - Crush Roller, Kural Electric, WF_pacman
 - Ponpoko by Sigma Enterprises, SD_ponpoko, WF_pacman
 - Eyes
 - Mr. TNT
 - Gorkans
 - Lizard Wizard
 - The Glob
 - Dream Shopper
 - Van Van Car
 - Ali Baba and 40 Thieves
 - Jump Shot
 - Shoot the Bull
 - Big Bucks
 - Driving Force
 - Eight Ball Action
 - Porky
 - MTV Rock-N-Roll Trivia (Part 2)
 - Woodpecker
 - Pacman Club / Club Lambada
 - Eeekk!

# References
 - Excellent disassembly analysis of the [Pac-Man's software music driver](http://www.vecoven.com/elec/pacman/pacman.html) by Frederic Vecoven. 
 - The [full Pac-man disassembly](http://umlautllama.com/projects/pacdocs/mspac/mspac.asm) by Scott 'Jerry' Lawrence including Frederic's comments. 
 - [Pac-man emulation guide](https://www.lomont.org/Software/Games/PacMan/PacmanEmulation.pdf) by Chris Lomont.
 - A list of various [sound chips](https://gamicus.gamepedia.com/Sound_chip).
 - [Programming for the Pac-Man or Pengo arcade platforms](http://umlautllama.com/projects/pacdocs/) by Scott Lawrence.
 - [WSG sound driver in MAME](https://github.com/mamedev/mame/blob/master/src/mame/drivers/pacman.cpp).