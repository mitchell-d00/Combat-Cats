<p align="center"><img src="logo.svg" width="96" alt="Combat Cats logo"></p>

# Combat Cats

A turn-based arena game in a single HTML file. Give a cat armour and weapons,
then fight other armed cats across a hex-mapped living room.

Combat Cats is a tribute to armed-animal tabletop games such as Battle Cattle.
Its rules, names and numbers are its own; it is not affiliated with or derived
from the text of any published game.

## Play

Open `index.html` in any browser. There is nothing to install or build.

To put it online, turn on GitHub Pages for this repository (Settings → Pages →
deploy from the `main` branch, root folder). The game will be served at
`https://<your-username>.github.io/<repo-name>/`.

## Building a cat

Each cat has 75 treats to spend on:

- **A breed.** Six to choose from, from the fast, light Siamese to the huge
  Maine Coon. Breed sets movement, free turns, Grit and how much weapon weight
  the cat can carry.
- **Armour** on four sides: front, right, rear and left, bought point by point.
- **Weapons**, one per side. A weapon only fires at targets on the side it is
  mounted on.

There are six ready-made designs, or pick Custom and build your own.

## Fighting

- Sides field one to three cats and take turns, one cat at a time.
- Movement costs 1 point to step forward, 2 to back up and 1 to turn one hex
  side. Nimble breeds get free turns first.
- Fire each weapon once per turn, at any point in the move. To hit, two dice
  must reach a target number of 7, adjusted for range, the weapon's accuracy
  and how fast the target is moving. The buttons show the percentage.
- A hit wears down the armour on the side it lands on. Whatever is left goes
  through to Grit, and may knock a weapon off. A cat with no Grit retires.
- **Pounce**: step forward at least once, then step into an enemy. A longer
  run-up hits more easily and harder. The victim is shoved back, slammed if
  there is no room, and bowled over unless it lands on its feet.
- Boxes block movement and shots. Puddles and litter stop a cat and hurt it.
  Catnip stops a cat firing for the rest of that turn.
- The last side with a cat awake wins. After 40 rounds, the side with more
  Grit left wins.

## Weapons

Claw Rakes, Hairball Launcher, Furball Gatling, Laser Pointer, Tuna Torpedo,
Hiss Flamer, Yarn Bola, Purr Cannon, Catnip Bomb and Litter Scatter. The
in-game help lists the cost, weight, damage and range of each.

## Sides

- **Player vs AI** — you build and command the Red side.
- **Player vs player** — two people build a side each and share the screen.
- **AI vs AI** — the computer plays both sides.

Keys: W or Up to step forward, S or Down to back up, A and D or Left and Right
to turn, E or Enter to end the turn. Firing is done with the buttons.

## Files

- `index.html` — the whole game: markup, styles and script
- `logo.svg` — repository logo and page icon
- `LICENSE` — MIT licence

## License

MIT. See `LICENSE`.
