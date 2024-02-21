Hardcoded move effects can be viewed at /moves/effects for BW2. On the left is a list of each move with a hard coded effect and the memory address of the code associated with that move. Changes to hardcoded effects require "output_arm9" to be set to true in session_settings.json

You can edit which move has a hardcoded effect by editing a move name, and it's corresponding address. 

Unfortunately, if you want to give a move an effect that is hardcoded, you will have to remove the hardcoded effect from another move. For example, I want to give the move Pound the move effect of U-Turn without replacing U-Turn. 


Step 1: Find the address associated with U-Turn by looking it up on the sidebar list. (35434913)

Step 2: Choose a move to replace. (Conversion)

Step 3: Find Conversion in the editable fields and replace it with "Pound" 

Step 4: Change the address of the former Conversion to the address from step 1: 35434913


Result: Pound will now use U-Turn's effect, and conversion no longer has it's old effect


List of Moves with hardcoded effects
```
Conversion
Camouflage
Haze
Dream Eater
Tri Attack
Secret Power
Chatter
Super Fang
Dragon Rage
Seismic Toss
Night Shade
Psywave
Snore
Last Resort
Flail
Reversal
False Swipe
Spider Web
Mean Look
Block
Endure
Sonicboom
Fake Out
Endeavor
Eruption
Water Spout
Refresh
Morning Sun
Moonlight
Synthesis
Wring Out
Crush Grip
Weather Ball
Protect
Detect
Splash
Curse
Thrash
Uproar
Petal Dance
Outrage
Brine
Wake Up Slap
Smellingsalt
Acupressure
Trump Card
Fly
Bounce
Dive
Dig
Solarbeam
Razor Wind
Sky Attack
Skull Bash
Encore
Twister
Gust
Earthquake
Surf
Sky Uppercut
Magnitude
Feint
Shadow Force
Struggle
Punishment
Taunt
Captivate
Belly Drum
Destiny Bond
Facade
Payback
Hidden Power
Minimize
Defense Curl
Stomp
Nightmare
Sucker Punch
Rollout
Ice Ball
Aromatherapy
Heal Bell
Memento
Spite
Rest
Lock On
Mind Reader
Reflect
Light Screen
Safeguard
Mist
Tailwind
Return
Frustration
Present
Torment
Imprison
Gravity
Grudge
Helping Hand
Gastro Acid
Role Play
Spikes
Toxic Spikes
Stealth Rock
Roost
Magnet Rise
Fury Cutter
Psycho Shift
Assurance
Conversion 2
Counter
Mirror Coat
Metal Burst
Revenge
Avalanche
Triple Kick
Gyro Ball
Pain Split
Follow Me
Worry Seed
Thunder Wave
Psych Up
Heart Swap
Power Swap
Guard Swap
Attract
Judgment
Natural Gift
Knock Off
Disable
Thief
Covet
Trick
Switcheroo
Mimic
Sketch
Jump Kick
Hi Jump Kick
Defog
Brick Break
Trick Room
Water Sport
Mud Sport
Charge
Perish Song
Leech Seed
Beat Up
Aqua Ring
Lunar Dance
Healing Wish
Metronome
Nature Power
Assist
Mirror Move
Me First
Copycat
Sleep Talk
Low Kick
Grass Knot
Focus Punch
Stockpile
Spit Up
Swallow
Future Sight
Doom Desire
Recycle
Pursuit
Pay Day
Bide
Snatch
Magic Coat
Teleport
U Turn
Baton Pass
Pluck
Bug Bite
Fling
Wrap
Bind
Fire Spin
Clamp
Sand Tomb
Magma Storm
Whirlpool
Rapid Spin
Whirlwind
Power Trick
Transform
Explosion
Selfdestruct
Focus Energy
Rage
Ancientpower
Ominous Wind
Silver Wind
Thunder
Blizzard
Wish
Lucky Chant
Foresight
Odor Sleuth
Miracle Eye
Growth
Venoshock
Rage Powder
Soak
Simple Beam
Entrainment
Clear Smog
Stored Power
Shell Smash
Hex
Acrobatics
Volt Switch
Wide Guard
Reflect Type
Power Split
Guard Split
Autotomize
Heavy Slam
Heat Crash
Wonder Room
Magic Room
Psyshock
Psystrike
Flame Burst
Electro Ball
Synchronoise
Chip Away
Sacred Sword
Echoed Voice
Incinerate
Bestow
Circle Throw
Dragon Tail
Retaliate
Foul Play
Smack Down
Final Gambit
After You
Quash
Round
Quick Guard
Ally Switch
Telekinesis
Sky Drop
Steamroller
Hurricane
Secret Sword
Relic Song
Techno Blast
Freeze Shock
Ice Burn
Water Pledge
Fire Pledge
Grass Pledge
Fusion Flare
Fusion Bolt
```
