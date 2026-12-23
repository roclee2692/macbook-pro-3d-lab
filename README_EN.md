# MacBook Pro 3D · Computer Architecture and OS Lab

A browser-based teaching simulator for a 14-inch 2021 MacBook Pro (A2442) reference configuration, built with React 18, TypeScript, Three.js, Zustand, Vite, and Vitest. It simulates hardware and operating-system mechanisms; it does not run real macOS or control real hardware.

## Run

Requires Node.js 18+ and npm:

```bash
npm ci
npm run dev
npm test           # 85 Vitest cases
npm run build      # output in dist/
```

Open <http://127.0.0.1:5191>. This audit used the npm path only. `npm ci`, `npm test`, `npm run typecheck`, and `npm run build` all passed in a Linux cloud environment. The repository also contains a pnpm lockfile, but that path was not tested. There is no GitHub Actions workflow, so these are local/manual results.

## What it contains

The lab covers a code-generated MacBook teardown, boot/data-flow scenarios, an educational M1 Pro/AArch64 simulator, CPU/memory/SSD/GPU experiments, and scheduling/thermal models. It includes provenance badges distinguishing official specifications, iFixit teardown observations, derived values, and teaching abstractions. The models are explanatory approximations, not measurements or production simulators.

## Validation boundaries

`npm test` currently reports 3 test files and 85 passing tests. `scripts/browser-smoke.mjs` defines 13 CDP/Chrome checks for WebGL rendering, flows, AArch64, memory, SSD, GPU, scheduling/thermal behavior, and three narrow layouts. The README preserves the historical 12/12 record and states that the complete 13-item run was not completed; do not interpret the script’s existence as a 13/13 result. No complete browser/WebGL acceptance is claimed.

The simulator uses simplified CPU, boot-chain, address, cache, timing, and thermal models. It does not run real macOS, and source values marked derived or teaching abstraction need not match a physical device.

## License

MIT License; see [LICENSE](LICENSE).
