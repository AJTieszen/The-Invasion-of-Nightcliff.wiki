Links in this page represent jumps from one menu to the next.

# Title Sequence:
> Screen 0 to 0.9
* Created with MS Visual Studio (quick - 3 sec. at most)
* Using the Simple Fast Media Library (SFML) (quick - 3 sec at most)
* NerdSquad Games Presents: (quick - 3 sec. at most)

# Title:
> screen 1
* Press start to begin.
> accepts all "action" buttons as well.

# Main Menu:
>screen 2
* [New Game](#New-Game) 
* [Load Game](#Load-Game)
* [Controller Type](#Controller-Type)
* [Graphics Settings](#Graphics-Settings)
* [Options](#Options)

# New Game:
> screen 3
* Enter save slot name (8 characters max)
* [PLAY!] button
> typing will require WASD supression.

# Load Game:
> screen 4
* SlotName, delete option
* SlotName, delete option
* SlotName, delete option
* blank space
* Clear All - confirmation

#  Controller Type:
> screen 5
* Nintendo Style (ABXY)
* XBox Style (BAYX)
* Keyboard Only (keyboard controls always active as backup)
* [Map Controller](#Map-Controller)
> Launches before title sequence if no saved mapping is found, autosaves after selection

# Map Controller:
> Screen 8
Controller buttons are mapped in the following order (keyboard buttons not as easily remappable, but may be possible down the road):
1. Confirm/Interact (standard: A/Enter)
2. Back/Sprint      (standard: B/Shift)
3. Inventory        (standard: Y/E)
4. Change Party     (standard: X/Q)
6. [Pause](#pause)  (standard: Start/Escape)
6. Move             (standard: Left Stick/D Pad/WASD/Arrows)
> Ask player to press left to determine whether horizontal axis is inverted and up to determine whether vertical axis is inverted

# Graphics Settings:
> screen 6
* Scanlines        - toggle overlay (sets intensity 50% when switched on)
* Scanlines        - set overlay intensity (sets toggle on when above 0%)
* Scale Factor     - set screen size (upscales from 200% (SD - ~480p) to 950% (4k - ~2160p) to in 25% increments)
* CRT Blur         - toggle (turns scanlines on when switched on, players allowed to override)
* Aspect Ratio     - cycle aspect ratios (pixel/4:3/16:9)
* Save             - Stores settings for next time game starts
* blank space
* Reset            - Restores defaults
* Apply & Exit     - Exits menu, does not save
> tooltips will display at bottom of screen

# Options:
> Screen 7
* Difficulty - cycle difficulty (easy = 120%/80% player and enemy attacks, normal = 100%/100%, hard = 80%/120%)
* populate as needed
* blank space
* ["Cheaty" Settings](#"Cheaty"-Settings)

# "Cheaty" Settings:
> Screen 9
* Max Frame Rate           - affects game speed as well (ranges from 50% (30 fps) to 1,000% (600 fps) in 25% increments) 
* Uncap Frame Rate         - runs game as fast as possible - not recommended as button repeat delay is not scaled
* Enemy Attack Multiplier  - scales enemy attack damage (ranges from 20% (easy) to 500% (ultra-hardcore) in 20% increments)
* Player Attack Multiplier - scales player attack damage (ranges from 20% (ultra-hardcore) to 500% (easy) in 20% increments)
* Elemental Multiplier     - scales buffs/debuffs for elemental weaknesses and resistances