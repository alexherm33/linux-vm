# Linux in je browser

AlmaLinux 9.7 en Debian 13 als terminal in de browser, om Linux-commando's te oefenen.
Alles draait lokaal in de browser (WebAssembly); er is geen server en geen internet in de VM.

Pagina: https://alexherm33.github.io/linux-vm/

## Hoe het werkt

- `images/` bevat de Dockerfiles van de twee systemen.
- De GitHub Actions-workflow bouwt ze, zet ze met [container2wasm](https://github.com/container2wasm/container2wasm) v0.8.5 om naar WebAssembly (x86_64 via de Bochs-emulator) en publiceert ze op GitHub Pages. De images staan dus niet in deze repo.
- `web/` is de pagina: [xterm.js](https://github.com/xtermjs/xterm.js), [xterm-pty](https://github.com/mame/xterm-pty), [browser_wasi_shim](https://github.com/bjorn3/browser_wasi_shim) en [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker) (nodig omdat GitHub Pages zelf geen COOP/COEP-headers stuurt).

## Licenties

De code in `web/worker.js`, `web/worker-util.js` en `web/wasi-util.js` is afgeleid van container2wasm (Apache-2.0).
De licenties van de gebruikte projecten staan in `licenses/`. De gegenereerde images bevatten software uit Debian en AlmaLinux (elk onder hun eigen licenties; broncode via de respectieve projecten) en de Linux-kernel en Bochs zoals container2wasm ze bouwt (GPL; broncode via container2wasm).
