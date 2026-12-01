POWER CLASH ARENA
=================
A colorful, kid-friendly fighting game with ten heroes and their animal partners,
rendered in real-time 3D (WebGL) with a rigged, animated character model, studio
environment lighting, soft shadows, ambient occlusion, clearcoat materials and bloom.
Double-click index.html to play (Chrome, Edge, or Firefox - no install needed).
Keep the lib folder next to index.html - it holds the 3D engine (Three.js).
If a browser cannot do WebGL, the game automatically falls back to 2D drawing.

MODES
  Quick Fight      You vs. the computer. Best of 3 rounds, 60 seconds each.
  Local 2-Player   Two players on one keyboard.
  Practice         Infinite health, no timer. Shows your key presses and the
                   next key of the combo you picked (press 1-4 to pick one).
  Towers           Climb 5 floors of tougher and tougher rivals, one round each.
  Campaign         A 4-chapter rivalry story for each hero with scenes between fights.
  Online with      Fight a friend over the internet. Add friends by code, invite them,
  Friends          pick heroes and play. Both players use their own Player 1 keys (or touch).

PLAYER 1 KEYS (all around WASD)   PLAYER 2 KEYS (default)
  A / D   Move                      Left / Right arrows  Move
  W       Jump                      Up arrow             Jump
  S       Crouch                    Down arrow           Crouch
  F       Quick attack              J                    Quick attack
  G       Heavy attack              K                    Heavy attack
  V       Grab                      L                    Grab
  R       Special power             I                    Special power
  E       Block (hold)              O                    Block (hold)
  Q       Call animal partner       U                    Call animal partner
  C       Comeback move             P                    Comeback move
  Esc     Pause + move list (both players). Keys can be changed in the pause menu.

Quick attack, heavy attack, and grab are exactly the same for every fighter.
Only the special power, quick specials, combos, partner, and comeback differ.

FIGHTERS AND SIGNATURE COMBOS (Player 1 keys - tap each key in order)
  Big combos are 4 keys, small combos are 3 keys. Six arenas: Sunny Park,
  Candy Volcano, Cloud City, Pixel Playground, Sunset Bay, Moon Base.
  Zip & Bolt the fox                  Thunder Run  F G R E     Spark Flip  F R G
     Flash Dash R R / Ground Spark hold S + R
  Boulder & Pebble the turtle         Rock Rumble  G F V R     Stone Pop   F G R
     Stone Charge R R / Stone Barrier hold S + R
  Kite & Pippa the owl                Sky Loop     F R G V     Dive Kick   W F R
     Wind Push R R / Backflip Gust hold S + R
  Glitch & Button the robo-rabbit     Spring Parade V F G E    Ricochet Rush G R V
     Bounce Shot R R / Spring Uppercut hold S + R
  Riptide & Coral the crab  (morphs into a SHARK - arm becomes a shark jaw on R)
     Shark Frenzy F G R V (giant shark chomp)   Whirlpool Spin G R V
     Tidal Torpedo R R (full shark) / Fin Surge hold S + R
  Blaze & Cinder the salamander  (morphs into a DRAGON - arm becomes a dragon claw on R)
     Inferno Wing F G R E (dragon flight)   Ember Spiral V G R (fire tornado)
     Dragon Dash R R (full dragon) / Flame Pillar hold S + R
  Frost & Floe the penguin  (morphs into a SNOWBALL and an ICE GOLEM - fist turns to ice on R)
     Blizzard Rush G F R E (ice golem slam)   Frost Bite F R V (freeze beam)
     Snowball Roll R R / Ice Wall hold S + R
  Nova & Comet the space cat  (morphs into a COMET - hand becomes a star on R)
     Meteor Shower R F G E (meteor drop)   Orbit Strike G V R (supernova)
     Comet Form R R / Gravity Well hold S + R
  Shade & Echo the bat  (ninja - teleports and makes shadow clones)
     Night Blade F R G V (shadow clone barrage)   Vanish Strike G R F (phantom drop)
     Blink Strike R R (teleports behind) / Smoke Bomb hold S + R
  Dusty & Cactus the armadillo  (cowboy - lasso yanks the opponent to you)
     Rodeo Round-Up V F R E (rodeo toss)   Six-Shooter F R G (sheriff star)
     Tumbleweed Tackle R R / Boot Stomp hold S + R

PRACTICE KEYS
  1-4  pick the combo to practice     5  reset positions
  6    toggle dummy block             7  drop to low health to try your comeback

TIPS
  - In a real fight the first hit of a combo has to land. In Practice it always works.
  - You can press the next combo key a little early - it gets queued.
  - A wrong key or a long pause resets the combo.
  - Animal partners recharge in 8 seconds (the ring under your health bar).
  - At 25% health or less, COMEBACK READY appears. Press your comeback key:
    if the opening hit lands, the timer freezes and your partner joins you
    for a 3-second team-up that deals 20% damage. One try per round.
  - Crouching ducks under most flying attacks. Grabs beat blocking.
  - Ice attacks freeze you for a moment. Smoke bombs daze. Gravity wells and
    whirlpools pull you in. Lassos yank you close.

ONLINE WITH FRIENDS
  1. Both players open the game and tap "Online with Friends".
  2. Each player has a friend code (like ABC-123). Swap codes and add each other,
     or just type a friend's code into "Play by code".
  3. A friend with a green dot is on their Online screen. Tap Invite. They tap Accept.
  4. Both pick a hero (the inviter is Player 1 on the left) and the fight starts.
     Pause works for both players. Rematch needs both players to press it.
  Online play needs an internet connection (it uses a free PeerJS signalling server to
  find your friend, then the match runs directly between the two browsers).
  If the two games ever fall out of sync the match ends and you can invite again.

PHONES AND TABLETS
  Open the game in a phone browser. It works sideways (biggest picture) or upright
  (the arena sits at the top and the controls fill the space below). Touch controls
  appear during fights: a direction pad on the left (up = jump, down = crouch) and
  buttons on the right for Quick, Heavy, Grab, Special, Block (hold), Pal (partner)
  and Comeback. Double-tap Special for the R R moves; hold down on the pad and tap
  Special for the "hold S + R" moves. The pause button (||) opens the move list, which
  shows the touch buttons instead of keyboard keys. In Practice, the COMBO / RESET /
  DUMMY BLOCK / LOW HP buttons replace the 1-7 keys. Local 2-Player needs a keyboard,
  so it is hidden on phones (it comes back as soon as a key is pressed). Phones use a
  lighter graphics setting so the 3D runs smoothly.

TESTING
  Open index.html?selftest=1 to run the built-in checks for every combo,
  assist, comeback cutscene, pause freeze, and key remapping.
