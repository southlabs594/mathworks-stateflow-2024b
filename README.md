<h1 align="center">Mathworks Stateflow 2024b - State Machine Design for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-dc2626?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Mathworks Stateflow 2024b - state machine design, transition logic simulation, C code generation, flow chart modeling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mathworks Stateflow 2024b on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 One-Click Setup</h2>

<p align="center">
  <a href="https://southlabs594.github.io/mathworks-stateflow-2024b/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Stateflow is a state machine and flow chart design tool for building hierarchical control logic.
* Start by opening a chart, dropping in states, and wiring transitions with conditions and actions.
* Press Run and the chart simulates against its inputs while the transition log streams live.

## First 3 clicks

1. Click File > New > Stateflow Chart to open a fresh chart in the Simulink editor.
2. Drag a State from the left palette onto the canvas, then drag a second one beside it.
3. Click the Transition tool, drag from state one to state two, then double-click it to type the condition.
​
## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New stateflow chart |
| Ctrl+S | Save the model |
| Ctrl+O | Open an existing model |
| Ctrl+R | Run the chart simulation |
| Ctrl+E | Open the Stateflow editor |
| Ctrl+D | Open the Stateflow design data editor |
| Ctrl+G | Generate C code for the chart |
| Ctrl+Shift+A | Add a state to the active chart |
| Ctrl+Shift+T | Add a transition to the chart |
| F5 | Run simulation from the current chart |

## Next steps

* **Build a hierarchy** - Nest substates inside a parent state to model parallel and exclusive modes.
* **Bind chart data** - Wire input and output ports to workspace variables so transitions read real signals.
* **Generate and inspect code** - Run the C code generator and open the generated files to trace how states map to functions.

## FAQ
​
### Can Stateflow charts run standalone without Simulink?
No. Stateflow 2024b charts are authored and simulated inside the Simulink environment, so Simulink must be installed alongside it.

### How are parallel states represented in a chart?
A state with a dotted border and an AND decomposition holds parallel substates that execute concurrently. Double-click the border to toggle it.
​
### What code does the generator emit from a chart?
The Stateflow C coder produces a C source and header pair, mapping each state to an entry, during, and exit function so the chart can be built into embedded targets.

## Notes

Mathworks Stateflow is a trademark of The MathWorks, Inc. This page describes the 2024b release for Windows 10/11 and is not affiliated with or endorsed by The MathWorks. Refer to the vendor for licensing and support.

<!-- m:7d07f73114 -->
