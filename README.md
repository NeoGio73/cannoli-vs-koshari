# Cannoli vs. Koshari

**Play: https://neogio73.github.io/cannoli-vs-koshari/**

A 3D food fight between southern Italy and Egypt that runs in a web browser (three.js). Every hit
raises the rival's damage percentage, and the higher it is, the farther they fly. Knock them off
the edge three times to win.

## Southern Italy

| Dish | From | Special move | What it does |
|---|---|---|---|
| Cannolo | Sicily | Ricotta cannon | Fires three helpings of ricotta, the last one huge |
| Arancino | Sicily | Etna erupts | Molten ragù rains down and burns |
| Margherita | Naples | Pizza volante | Spins out flat, then comes back around |
| Sfogliatella | Naples | Flake storm | Sheds its layers as a whirl of flakes |
| 'Nduja | Calabria | Calabrian fire | Breathes a long jet of chili flame |
| Burrata | Puglia | Cream bomb | Swells up, then bursts |

## Egypt

| Dish | Special move | What it does |
|---|---|---|
| Koshari | Mix it all | Whirls the whole bowl, then splashes hot shatta |
| Ta'ameya | Hot from the oil | Pinballs around, sizzling |
| Molokhia | The shahqa | One giant gasp drags the rival in |
| Ful Medames | Ful barrage | Fires beans, then one giant one |
| Basbousa | Syrup slide | Skates in on hot syrup |
| Mahshi | All wrapped up | Wraps the rival in vine leaves |

Both kitchens fight with the long staff, after two stick-fighting traditions: tahtib in Egypt and
paranza in Sicily. For a smash, Italy swings a wooden spoon and Egypt brings out the shibshib, the
flip-flop.

## Arenas

| Arena | Watch out for |
|---|---|
| Etna terrace | Falling lava |
| Naples pizzeria | A giant pizza wheel |
| Khan el-Khalili | Very hungry bread |
| Nile felucca | Waves that tilt the deck |

## Modes

- **Grand tour:** beat all six dishes from the other kitchen, with its captain last.
- **Quick match:** choose your rival, the arena and one of three difficulty levels.
- **Two players:** share one keyboard, or use gamepads.
- **Team of three:** in a quick match or with two players, bring three dishes with one life each.

## Controls

| | One player | Two players: P1 | Two players: P2 | Gamepad |
|---|---|---|---|---|
| Move | WASD or arrows | WASD | Arrows | Left stick |
| Hit | J | F | J | Square / X |
| Smash (hold to charge) | K | G | K | Triangle / Y |
| Special (full bar) | L | H | L | R1 or R2 |
| Jump (twice in the air) | Space | Space or R | I | Cross / A |
| Dodge | Shift | Left Shift or T | U or Right Shift | Circle / B |
| Pause | Esc or P | Esc or P | Esc or P | Options / Start |

On a phone or tablet, the game shows a stick and buttons on the screen.

## How it is built

The game is in `index.html`, with no build step. The models and textures are all made in code.
The music and most hits are recordings in `audio/`, loaded only when a screen needs them. If they
can't be loaded, the game plays its own generated tunes and hits instead. three.js (r170) loads from jsDelivr and the
fonts (Rakkas and Cairo) from Google Fonts, so the game needs an internet connection and a browser
with WebGL 2. It lowers its own picture quality on slower computers.

To run it locally, serve the folder with any web server, for example `python3 -m http.server`.

## Credits

A companion to [Ube Uprising](https://neogio73.github.io/ube-uprising/), built on the same engine.
Both were inspired by [Yum Cha Rumble](https://arcade.goldy.xyz/games/yum-cha-rumble/), a dim sum
fighting game on Goldy Arcade. The characters, arenas and code here are original.

Music by Piccola Orchestra Popolare Cantodinizio with Lavinia Mancusi, Kevin MacLeod, Nerevarin and
the US Air Force Strings, plus four Victor records from 1916 to 1919. Track names, licenses and links
are in [audio/CREDITS.md](audio/CREDITS.md).

The code is under the MIT License. See [LICENSE](LICENSE). The recordings in `audio/` keep their own licenses.
