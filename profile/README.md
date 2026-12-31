<p align="center">
  <a href="https://github.com/falkonda/falkonda"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="engine-still.webp">
    <img src="engine.webp" width="100%" alt="A radial engine with seven finned cylinders runs: its crank turns, and in two cylinders that are cut open the pistons go up and down">
  </picture></a>
</p>

<h2 align="center">Circuit boards and 3D parts, in one program</h2>

<p align="center">
  Fast and native, written in Rust. Free and open source.<br>
  No cloud, no account, no language model needed.
</p>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/releases/latest/download/falkonda-linux.tar.xz"><img src="get-linux.svg" height="56" alt="Download for Linux, early test version"></a>
  <a href="https://github.com/falkonda/falkonda/releases/latest/download/Falkonda-Setup.exe"><img src="get-windows.svg" height="56" alt="Download for Windows, early test version"></a>
  <a href="https://github.com/falkonda/falkonda/blob/main/docs/guide/README.md"><img src="read-guide.svg" height="56" alt="Read the guide: from an empty page to a board"></a>
</p>

<p align="center"><sub>
  Windows warns at the first start, because the file is not signed yet: click "More info", then "Run anyway".
</sub></p>

<p align="center"><sub>
  85 parts, written in <a href="https://github.com/falkonda/PartScript/blob/main/examples/radial-engine.kern">one short script</a> for this page. Falkonda made the film. Nobody has built the engine.
</sub></p>

<br>

<h2 align="center">From a schematic to a board that runs</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/blob/main/docs/guide/README.md"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="schematic-to-board-still.webp">
    <img src="schematic-to-board.webp" width="100%" alt="A film of Falkonda's window: the schematic of a weather station, its parts find their places, the board gets smaller, tracks appear, the board stands there in 3D, and then its display counts the seconds">
  </picture></a>
</p>

<p align="center">
  Falkonda places the parts, makes the board smaller, lays the tracks and switches it on.<br>
  Or you do it by hand, as in KiCad. The waiting is cut out of this film.
</p>

<br>

<h2 align="center">Boards as big as yours</h2>

<p align="center">
  <img src="cern-board-3d.webp" width="100%" alt="CERN's VME-WREN board in Falkonda's 3D view: a green board full of chips, with long white connectors along its edge">
</p>

<p align="center">
  <img src="cern-board-tracks.webp" width="100%" alt="The same board from above, close: hundreds of red and blue tracks run from a large chip to its memory">
</p>

<p align="center">
  A board of CERN with 1,508 parts on 12 layers of copper, opened from its KiCad file.<br>
  Falkonda also reads Altium, Eagle, OrCAD, Allegro, PADS, EasyEDA, DipTrace and CADSTAR.<br>
  Boards that bend and several boards in one product work too.
</p>

<br>

<h2 align="center">It lays the tracks</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/blob/main/ecad/docs/notes/autorouter-tests.md"><img src="tracks-in-numbers.webp" width="100%" alt="12,065 connections on 44 boards, laid again: 6 left open, 388 before. 4 rules broken, 1,666 before."></a>
</p>

<p align="center">
  Falkonda laid the tracks of 44 boards from KiCad's demos and tests again, in about 21 minutes.<br>
  "Before" is how people left them, and some were never finished.
  <a href="https://github.com/falkonda/falkonda/blob/main/ecad/docs/notes/autorouter-tests.md">How it was measured</a>
</p>

<br>

<h2 align="center">It runs your board before you order it</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/blob/main/ecad/docs/guide/run.md"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="board-running-still.webp">
    <img src="board-running.webp" width="100%" alt="A weather station running in Falkonda: the clock on its display counts, a blue lamp blinks, and sliders set what the sensors feel">
  </picture></a>
</p>

<p align="center">
  The chip runs its real program, the display shows what the sensors measure, and the sliders are the weather.<br>
  Press its button. Pull its plug. See how warm it gets.
</p>

<br>

<h2 align="center">Machines, not only parts</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="engine-in-falkonda-still.webp">
    <img src="engine-in-falkonda.webp" width="100%" alt="The engine turning in Falkonda's window, with the list of its parts on the left and its mass and size on the right">
  </picture></a>
</p>

<p align="center">
  Sketch it, put it together, let it move. Falkonda looks whether parts run into each other,<br>
  how much a part can carry and how hot it gets, and draws the sheet for the workshop.<br>
  It opens STEP, SolidWorks, Fusion 360, DXF, SVG and STL files.
</p>

<br>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/blob/main/docs/guide/README.md"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="sketch-to-part-still.webp">
    <img src="sketch-to-part.webp" width="100%" alt="A film of Falkonda's window: a slot and two circles are drawn, pulled up into a solid, and its edges get round">
  </picture></a>
</p>

<p align="center">
  Draw a shape, pull it up, round its edges. Change a number later, and the part follows.<br>
  <a href="https://github.com/falkonda/falkonda/blob/main/docs/guide/README.md">The guide</a> shows every tool in a short film.
</p>

<br>

<h2 align="center">The whole product runs before it exists</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/blob/main/cad/docs/guide/assemblies.md#simulate-the-whole-product"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="simulate-still.webp">
    <img src="simulate.webp" width="100%" alt="A red and white barrier beside its circuit board in Falkonda. A click on Run, a click on the button of the board, and the arm swings up, waits and comes down again, while the speed and the current of the motor are drawn beside it">
  </picture></a>
</p>

<p align="center">
  The program on the board turns the motor, and the motor lifts the arm with its true weight.<br>
  Parts push each other, fall and press the switches of the board. New in 0.8.0.
</p>

<br>

<h2 align="center">Ready for the mill, the printer and the laser</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda/blob/main/cad/docs/guide/milling.md"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="milling-still.webp">
    <img src="milling.webp" width="100%" alt="An aluminium part is milled from both sides in Falkonda's simulation: the tool clears the block, layer by layer, until the part is left">
  </picture></a>
</p>

<p align="center">
  <b>Mill it.</b> Falkonda proposes tools and steps, writes the G-code, and shows what would go wrong. New in 0.8.0.
</p>

| | |
| --- | --- |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="strength-still.webp"><img src="strength.webp" alt="A force pulls on an arm. It bends, and colours from blue to red show where the load is high"></picture> | <picture><source media="(prefers-reduced-motion: reduce)" srcset="printing-still.webp"><img src="printing.webp" alt="The arm grows on the plate of a 3D printer, layer by layer"></picture> |
| **Does it hold?** Strength and heat, before it is made | **Print it.** The slicer is built in |
| <picture><source media="(prefers-reduced-motion: reduce)" srcset="sheet-metal-still.webp"><img src="sheet-metal.webp" alt="A tray of sheet metal folds flat and up again"></picture> | <picture><source media="(prefers-reduced-motion: reduce)" srcset="picture-still.webp"><img src="picture.webp" alt="The arm in blue anodised aluminium turns on a dark ground, as in a photo"></picture> |
| **Bend it** from sheet metal, and save the flat shape for the laser | **Show it.** Realistic pictures and product videos |

<p align="center"><sub>
  Milling, printing and sheet metal were only tried in tests, and no real machine has run the G-code yet.<br>
  Let the mill run it in the air first, with a hand on the stop. Begin with something small.<br>
  The arm bends 1,000 times less than the picture shows.
</sub></p>

<br>

<h2 align="center">It turns a few lines into real parts</h2>

<p align="center">
  <a href="https://github.com/falkonda/PartScript"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="gearbox-turning-still.webp">
    <img src="gearbox-turning.webp" width="100%" alt="A planetary gearbox turning: an orange gear in the middle drives five brass gears inside a black ring">
  </picture></a>
</p>

```kern
sun=solid(18,0.9,1.25,-1,15.8)
planet=solid(12,0.9,1.25,-1,-15.8*18/12)
planets=[planet.rotate(Z,2.5*72*k+165).at(at(22.5,72*k)) for k in range(5)]
```

<p align="center">
  These gears come from a <a href="https://github.com/falkonda/PartScript/blob/main/examples/gearbox.kern">script of 95 lines</a> in
  <a href="https://github.com/falkonda/PartScript"><b>PartScript</b></a>, our small language for exact 3D parts.<br>
  You can write it, and so can your AI. Out come files for printers, workshops, Blender and other CAD programs.
</p>

<br>

<h2 align="center">One changes, the other follows</h2>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="board-to-case-still.webp">
    <img src="board-to-case.webp" width="100%" alt="A film: glowing tracks run across a black circuit board, its parts land on it, its lights come on, and a white case closes around it">
  </picture>
</p>

<p align="center">
  Open a board and press <b>Make a case</b>. Posts, openings, holes for the lights and buttons come from the board.<br>
  Change one, and the other follows with a click.
</p>

<p align="center"><sub>
  Falkonda placed the 35 parts of this board and laid its 70 connections by itself, in 22 seconds, without breaking a design rule.<br>
  The film is rendered from the board's own file. The board has never been built. Only our mark on the lid was added.
</sub></p>

<br>

| | | |
| --- | --- | --- |
| **[Falkonda](https://github.com/falkonda/falkonda)** | Boards and 3D parts in one window: change one, and the other follows. Opens KiCad, Altium, STEP, SolidWorks and Fusion 360 files. An early test version, so expect mistakes | [Download](https://github.com/falkonda/falkonda/releases/latest) |
| **[Circuit boards](https://github.com/falkonda/falkonda/tree/main/ecad)** | The code of the circuit boards in Falkonda, with all measured numbers | [Read](https://github.com/falkonda/falkonda/tree/main/ecad#readme) |
| **[PartScript](https://github.com/falkonda/PartScript)** | Exact 3D parts from short scripts, for people and AIs | [Download](https://github.com/falkonda/PartScript/releases/latest) |
| **[Parts](https://github.com/falkonda/parts)** | Symbols, footprints and 3D files that everybody can add to. Falkonda finds them by itself | [Add a part](https://github.com/falkonda/parts#add-a-part) |

<p align="center">
  <a href="https://github.com/falkonda/falkonda/issues/new/choose"><b>Try it with one of your boards and tell us what is wrong</b></a> ·
  <a href="https://github.com/orgs/falkonda/projects/1">Roadmap</a> ·
  <a href="https://github.com/falkonda/falkonda/blob/main/CONTRIBUTING.md">Write code with us</a>
</p>

<p align="center"><sub>A clean check is not a tested board. Look through every design before you order it, and measure a part that has to fit.</sub></p>

<p align="center"><sub>
  The large board is <a href="https://gitlab.com/kicad/code/kicad/-/tree/master/demos/vme-wren">VME-WREN</a> by CERN, from KiCad's demos, under
  <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>, and so are its two pictures. CERN and KiCad have nothing to do with Falkonda.
</sub></p>
