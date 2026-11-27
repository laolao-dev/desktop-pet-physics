# Desktop Pet Physics

Small standalone TypeScript module (`physics.ts`) for clamping a `220 × 240` desktop-pet window to a screen work area and simulating 2D gravity, edge bounces, damping, and settling.

**Status:** Experimental, not maintained

## Why

Desktop-overlay widgets need lightweight frame-step boundary math (`bounds`, `fit`, `flight`) that keeps windows inside usable monitor coordinates after throws or resizes without pulling in a full 2D physics engine. This repository extracts the pure TypeScript trajectory and clamping component into a zero-dependency module runnable directly on Node.js 24.

## Quickstart

Requires Node.js 24+ (uses built-in TypeScript type stripping; `0` npm dependencies):

```sh
node --test test.mjs
node example.mjs
```

`node --test test.mjs` runs `2/2` unit checks ([test.mjs](test.mjs): off-screen clamping and full landing/settling trajectory; see [VALIDATION.md](VALIDATION.md)). Import `bounds`, `fit`, and `flight(state, workArea, dtSeconds)` from [physics.ts](physics.ts).

## Limitations

- **Math module only, not a desktop app:** Contains only the 11-line geometry/trajectory module, example script, and unit tests—no Electron/GUI window shell, animation state machine, controller, or character artwork is included.
- **Fixed window constants & minimal input guards:** Window dimensions (`W = 220`, `H = 240`) and bounce/damping coefficients are hardcoded, with minimal validation for `NaN`, negative `dt`, or work areas smaller than `228 × 248`.

## License

Licensed under [MIT](LICENSE) (see [THIRD_PARTY.md](THIRD_PARTY.md)).
