<p align="center">
  <a href="https://github.com/falkonda/falkonda-ecad"><picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="board-to-case-still.webp">
    <img src="board-to-case.webp" width="100%" alt="A film: glowing tracks run across a black circuit board, its parts land on it, its lights come on, and a white case closes around it">
  </picture></a>
</p>

<h2 align="center">You draw the schematic. Falkonda makes the board.</h2>

<p align="center">
  Circuit boards and 3D design that belong together, in fast, native programs written in Rust.<br>
  Free and open source. No cloud, no setup, no language model needed.
</p>

<p align="center">
  <a href="https://github.com/falkonda/falkonda-ecad/releases/latest/download/ecad-linux.tar.xz"><img src="button-linux.svg" height="44" alt="Download for Linux"></a>
  <a href="https://github.com/falkonda/falkonda-ecad/releases/latest/download/Falkonda-Setup.exe"><img src="button-windows.svg" height="44" alt="Download for Windows"></a>
  <a href="https://github.com/falkonda/falkonda-ecad/blob/main/docs/README.md"><img src="button-guide.svg" height="44" alt="Read the guide"></a>
</p>

<p align="center"><sub>
  Falkonda placed the 35 parts of this board and laid its 70 connections by itself, in 22 seconds, without breaking a design rule.<br>
  The film is rendered from the board's own file. The board has never been built.
</sub></p>

<br>

<h2 align="center">It lays the tracks</h2>

<p align="center">
  <a href="https://github.com/falkonda/falkonda-ecad/blob/main/docs/notes/autorouter-tests.md"><img src="tracks-in-numbers.webp" width="100%" alt="12,065 connections on 44 boards, laid again: 6 left open, 388 before. 4 rules broken, 1,666 before."></a>
</p>

<p align="center">
  Falkonda laid the tracks of 44 boards from KiCad's demos and tests again, in about 21 minutes.<br>
  "Before" is how people left them, and some were never finished.
  <a href="https://github.com/falkonda/falkonda-ecad/blob/main/docs/notes/autorouter-tests.md">How it was measured</a>
</p>

<br>

<h2 align="center">It runs your board before you order it</h2>

<p align="center">
  <img src="switched-on.webp" width="100%" alt="Close to the switched on board: a green and a blue lamp light up the chips between glowing tracks">
</p>

<p align="center">
  <a href="https://github.com/falkonda/falkonda-ecad/blob/main/docs/guide/run.md"><img src="board-running.webp" width="100%" alt="A weather station running in Falkonda: its display shows the time and the weather, a blue lamp glows, and sliders set what the sensors feel"></a>
</p>

<p align="center">
  The chip runs its real program, the display shows what the sensors measure, and the sliders are the weather.<br>
  Press its button. Pull its plug. See how warm it gets.
</p>

<br>

<h2 align="center">It turns a few lines into real parts</h2>

<p align="center">
  <a href="https://github.com/falkonda/PartScript"><img src="gearbox-turning.webp" width="100%" alt="A planetary gearbox turning: an orange gear in the middle drives five brass gears inside a black ring"></a>
</p>

```kern
sun=solid(18,0.9,1.25,-1,15.8)
planet=solid(12,0.9,1.25,-1,-15.8*18/12)
planets=[planet.rotate(Z,2.5*72*k+165).at(at(22.5,72*k)) for k in range(5)]
```

<p align="center">
  These gears come from a <a href="https://github.com/falkonda/PartScript/blob/main/examples/gearbox.kern">script of 95 lines</a> in
  <a href="https://github.com/falkonda/PartScript"><b>PartScript</b></a>, our small language for exact 3D parts.<br>
  You can write it, and so can your AI. Out come files for the printer, the workshop and other CAD programs.
</p>

<br>

<h2 align="center">Next: the case grows around the board</h2>

<p align="center">
  <img src="case-around-board.webp" width="100%" alt="A white case, open: the lid floats above the lit circuit board, which floats above the lower half">
</p>

<p align="center">
  Posts for the screws, an opening for the plug, holes for the lights, a button through the lid:<br>
  Falkonda CAD worked it all out from the board. Only our mark on the lid was added.<br>
  Change the board, and the case follows. <b>Coming.</b>
</p>

<br>

| | | |
| --- | --- | --- |
| **[Falkonda ECAD](https://github.com/falkonda/falkonda-ecad)** | Circuit boards from the schematic to the factory, in a window or as a command. Opens and saves KiCad's files | [Download](https://github.com/falkonda/falkonda-ecad/releases/latest) |
| **[PartScript](https://github.com/falkonda/PartScript)** | Exact 3D parts from short scripts, for people and AIs | [Download](https://github.com/falkonda/PartScript/releases/latest) |
| **Falkonda CAD** | 3D parts from sketch to print, and the case around your board | *Coming* |
| **Falkonda** | Board and case in one window: change one, and the other follows | *Coming* |

<p align="center">
  <a href="https://github.com/falkonda/falkonda-ecad/issues/new/choose"><b>Open one of your boards and tell us what is wrong</b></a> ·
  <a href="https://github.com/orgs/falkonda/projects/1">Roadmap</a> ·
  <a href="https://github.com/falkonda/falkonda-ecad/blob/main/CONTRIBUTING.md">Write code with us</a>
</p>

<p align="center"><sub>A clean check is not a tested board. Look through every design before you order it.</sub></p>
