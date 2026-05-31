# Classic Browser DoS Simulation (Jokeware PoC)

This repository contains a modern JavaScript-based implementation of a classic browser-based Jokeware attack, inspired by the historical "You Are An Idiot" script from the early 2000s. 

This project is a Proof of Concept (PoC) designed for security analysts, browser developers, and system administrators to study resource exhaustion, infinite loops, and modern browser sandboxing capabilities.

---

## 🔬 Analysis of Technical Mechanics

The script leverages legacy web behaviors and aggressive DOM manipulation to trigger an intentional Client-Side Denial of Service (DoS):

1. **Logical Fork-Bomb (`spawnMassiveIdiots`)**: Utilizes asynchronous execution loops around `window.open()` to rapidly spin up independent window threads. This mimics a Fork-Bomb attack vector on the browser's process-rendering architecture.
2. **Persistence Loops (`lockTab`)**: Hooks into the `beforeunload` and `unload` lifecycle events of the browser document. It attempts to block clean tab termination by trapping execution inside a blocking dynamic synchronization loop (`while(true)` coupled with `alert()`).
3. **Audio Synthesis (`playIdiotSound`)**: Generates an offline dual-tone siren effect using the hardware-accelerated Web Audio API (`AudioContext`). This bypasses the need for fetching external digital audio files.
4. **UI Disruption & Strobe**: Implements high-frequency background color modification coupled with dynamic window relocation algorithms (`window.moveTo`), aiming to stress test desktop window management layers.

---

## 🛡️ Modern Browser Mitigation (How to Defend)

Executing this script on modern, fully updated browsers (like Chrome, Firefox, or Edge) will demonstrate how modern sandbox controls successfully mitigate historical malware tactics:

- **Popup Blockers**: Modern browsers aggressively block un-triggered or cascaded `window.open()` calls, neutralizing the propagation phase.
- **Process Isolation**: Chromium-based tab architecture restricts resource spikes to a single isolated sandboxed tab renderer, preventing an operating system crash.
- **Event Restrictions**: Modern browser security policies largely ignore aggressive blocking mechanisms inside `beforeunload` events to guarantee users can force-close tabs.

---

## 🚀 Execution & Safety Guidelines

> ⚠️ **CRITICAL REQUIREMENT**: Review or execution of this logic must take place strictly inside isolated training sandboxes or specialized malware analysis environments.

To deploy the interface for examination:
1. Ensure the source file is saved with the `.html` extension (e.g., `index.html`).
2. Open the file strictly inside an isolated testing environment.

---

## ⚖️ Legal & Educational Disclaimer

**IMPORTANT NOTICE:** This software is provided strictly for educational purposes, defensive reverse-engineering studies, and browser security architecture analysis. 

The author assumes **no liability** and is not responsible for any operational disruptions, system hangs, or hardware stress caused by testing this proof of concept code outside controlled, authorized environments.
