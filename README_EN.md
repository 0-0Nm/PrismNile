# Eclipse · PrismNile 60 (LX)

[简体中文](./README.md) · **English**

<p align="center"><a href="./media/en/poster.jpg"><img src="./media/en/banner.jpg" width="100%" alt="Eclipse · One turn. A kingdom falls. Open the full poster"></a></p>

**[Download for Android (APK)](https://github.com/0-0Nm/PrismNile/releases/download/v60/PrismNile-60.apk) · [Download the single-file web version (HTML)](https://github.com/0-0Nm/PrismNile/releases/download/v60/PrismNile-60.html)**

A laser chess and optics puzzle game by [0-0Nm](https://github.com/0-0Nm). Turn a mirror and you might send a beam straight at the enemy king—or open a path to your own.

If your browser displays the source code, save it as `PrismNile-60.html` and open it in a recent version of Chrome. Both editions support English and Simplified Chinese. Solo and pass-and-play games work offline. Remote matches require an internet connection.

## Where to start

Switch between activities under **Settings → Mode**.

**Laser chess**: Play against the AI, share a device with a friend, or invite someone online. Start with one of five standard setups. Trace the beam before deciding whether to move, rotate a piece, or fire. In timed matches, the clock keeps running in the background.

<img src="./media/mirrors.jpg" width="620" alt="A single mirror, a double mirror and a splitter, left to right.">

From left to right: the **single mirror** reflects on its bright side but is lost on a hit from behind. The **double mirror** reflects on both sides. The optional **splitter** sends one beam straight through and reflects another.

### Try a puzzle: turn just one mirror

The beam starts at the lower left and travels right. The red line shows its current path. Which mirror would you turn 90° to light the gold star: **A** or **B**?

<img src="./media/puzzle.jpg" width="520" alt="The beam turns right at A and down at B. The star is directly above B.">

<details>
<summary>Reveal the answer and trace the beam</summary>

**Turn B.** A already sends the beam to the correct column. Turn B from `＼` to `／` to reflect the light up to the star.

<img src="./media/answer.jpg" width="520" alt="After B rotates, the teal beam turns upward and hits the star.">

</details>

**Optics puzzles**: Start with 60 classic rotation puzzles, then try 120 advanced placement puzzles and 120 optimal-solution challenges. Some boards appear in multiple sets with different goals. Optimal solutions are judged by how many mirrors from the tray remain on the board at the end.

**Workshop**: Build boards from 4×4 to 10×8 with light sources, mirrors, gates, and targets. Playtest your design and share it as JSON. Press and hold the verification button to toggle deeper analysis. The search has a time limit, so a puzzle may still be solvable even if the solver finds no solution.

## Replays and custom setups

Use the Royal Archive to replay matches, save favorites, and review your results. The showcase displays your highest medal in each series. The Hall of Honors keeps your full progress across all 48 medals. To explore a new opening, create a custom setup and compare evaluations before and after each adjustment. A high score is not proof of a forced win.

There’s also an Easter egg hidden in the game.

## A pocket guide to Eclipse

Four panels, two sides. Start with your first duel, then flip over for a puzzle, the workshop and replays. **Select the brochure to read the eight-page PDF.**

<p align="center"><a href="./media/en/guide.pdf"><img src="./media/en/fold.jpg" width="640" alt="Front and back of the Eclipse accordion brochure"></a></p>

[Full poster](./media/en/poster.jpg) · [Front](./media/en/front.jpg) · [Back](./media/en/reverse.jpg) · [Eight-page PDF](./media/en/guide.pdf) · [Interactive bilingual guide](./media/PrismNile-Guide.html)

For the interactive guide, select **Download raw file** on the file page, then open the saved HTML in a browser. Switch to English, swipe through the panels, or choose **Unfold** and tap a panel to read it.

## Online play and local saves

- Invite only people you trust. Don’t forward invitations. Compare verification codes before playing. Matches may use a public relay, so keep privacy and connection reliability in mind.
- Android and web saves do not sync automatically. Export important games, setups, settings, and workshop creations before updating. Don’t uninstall the previous app or clear its data.
- Browsers may store progress separately for each file path. Keep the original file before renaming it, moving it, or switching browsers. Exporting individual items is not a full backup.

You can manage your local account and records under **Settings → About**. Export anything you want to keep before clearing data.

## About Eclipse

| Item | Details |
| --- | --- |
| Creator | [0-0Nm](https://github.com/0-0Nm) · [Project repository](https://github.com/0-0Nm/PrismNile) |
| Edition | Eclipse · NILE LX (60) · Hobby adaptation demo |
| Production model (as credited in the game) | GPT 6.3 Astra |
| Graphics and sound | Canvas 2D projection, procedurally drawn pieces, and locally synthesized audio |

### Special sponsor · 智纽 API Platform

I started building Eclipse as a hobby. To my surprise, the owner of 智纽 reimbursed me **CNY 88.80** in development costs. Thank you for the support!

[Explore the API relay (direct link, no referral)](https://ai.apizn.com/) · [Sign up with my referral link (aff)](https://ai.apizn.com/sign-up?aff=gsVo)

Use the direct link if you just want to explore. If you choose the referral link, I may earn a reward when you sign up. You don’t need a 智纽 account to play Eclipse.

### Inspirations and acknowledgments

Laser chess design credits go to **FACTOR 10 Design, Luke, and Michael**. The board game draws inspiration from *Khet: The Laser Game* by Innovention Toys and *Laser Chess* by ThinkFun. *Laser Maze* inspired the optics puzzles.

The setups follow a Chinese-language rulebook. Some piece positions and mirror orientations still need verification. The beam-splitting rules are a custom variant. Eclipse is an independent, unofficial project and is not endorsed by the original creators.

BlueLine Games developed the digital edition of *Khet 2.0*. On Steam: [Khet 2.0](https://store.steampowered.com/app/312720/) · [Eye of Horus expansion](https://store.steampowered.com/app/327610/)

### How does the AI choose a move?

The production credit refers to a tool used to make the game. Your opponent is a search engine running on your device, not a chat model.

- **Matches**: The engine traces beams, checks which pieces would be removed and whether a king would be hit, then weighs remaining material and threats. Difficulty controls the search budget. Playing style changes which trade-offs the engine favors.
- **Study**: The engine selects candidate moves and searches them at increasing depths within a time limit. Alpha–beta pruning skips branches that cannot change the current decision. Designer mode checks replies under the variant’s rules.
- **Reading scores**: A score is not a win probability. A short search can miss a forced win several turns ahead.

### Research and further reading

These works came up in development discussions or are suggested for further reading. Listing them does not imply use of their authors’ code or model weights.

1. Nijssen — [Using Intelligent Search Techniques to Play the Game Khet](https://dke.maastrichtuniversity.nl/pim.nijssen/pub/msc.pdf) (PDF)
2. Nijssen & Uiterwijk, BNAIC 2009 — [Khet game-tree search](https://dke.maastrichtuniversity.nl/pim.nijssen/pub/bnaic09.pdf) (PDF)
3. Khet · Alpha–Beta — *Alpha beta based Khet agents and their optimizations*
4. MIT · Leiserchess — Laser chess rules and engine design project
5. RulesPal — [Laser Chess · Rulebook](https://www.rulespal.com/laser-chess/rulebook)

## Version 60 checksums (SHA-256)

```text
bdd92dfc6c9bfc03cb4cd75e3a708ccb3d0b87a3a13316449f2477ddea63107a  PrismNile-60.apk
f1c7d68f3db026793956e6d16e63bc61f6e861e2f1a074e8438f2d27510911b0  PrismNile-60.html
```
