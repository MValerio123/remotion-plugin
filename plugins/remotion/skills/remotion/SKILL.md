---
name: remotion
description: Build videos programmatically with Remotion (React + TypeScript). Use when creating, animating, or rendering videos in code — compositions, sequences, transitions, useCurrentFrame animation, spring/interpolate motion, audio/video/image assets, and CLI or Lambda rendering. Triggers on "make a video", "Remotion", "render a video", "animate with code", "create-video".
---

# Remotion — Programmatic Video

Remotion makes videos with React. All output is valid React in TypeScript. Every visual is a component; time is a number (`frame`).

## Scaffold a project
```
npx create-video@latest --blank
```
Structure: entry `src/index.ts` (`registerRoot(Root)`) → `src/Root.tsx` (holds `<Composition>`s) → component files.

```tsx
// src/Root.tsx
import {Composition} from 'remotion';
import {MyComp} from './MyComp';

export const Root: React.FC = () => (
  <Composition id="MyComp" component={MyComp}
    durationInFrames={120} width={1920} height={1080} fps={30} defaultProps={{}} />
);
```
Defaults: `fps={30}`, `1920×1080`, `id="MyComp"`. `defaultProps` must match the component's props.

## Animate with the frame
`useCurrentFrame()` drives everything (frames start at 0). Never use `Math.random()` — Remotion must be deterministic; use `random('seed')` instead.

```tsx
import {useCurrentFrame, interpolate, spring, useVideoConfig} from 'remotion';

const frame = useCurrentFrame();
const opacity = interpolate(frame, [0, 30], [0, 1], {
  extrapolateLeft: 'clamp', extrapolateRight: 'clamp',   // always clamp by default
});
const {fps} = useVideoConfig();
const scale = spring({fps, frame, config: {damping: 200}});
```

## Composition primitives
| Need | Use |
|---|---|
| Stack layers (z-order) | `<AbsoluteFill>` — later children render in front |
| Delay / time-box an element | `<Sequence from={10} durationInFrames={20}>` (child `useCurrentFrame()` resets to 0) |
| Play clips back-to-back | `<Series>` with `<Series.Sequence durationInFrames={n} offset={…}>` |
| Clips with transitions | `<TransitionSeries>` from `@remotion/transitions` — `.Sequence` and `.Transition` must alternate |

## Assets
| Asset | Tag | Package |
|---|---|---|
| Video | `<Video src trimBefore trimAfter volume>` | `@remotion/media` |
| Audio | `<Audio src trimBefore trimAfter volume>` | `@remotion/media` |
| Image | `<Img src>` | `remotion` |
| GIF | `<Gif src>` | `@remotion/gif` |

Local files live in `public/` and are referenced with `staticFile('file.mp4')`. `volume` is 0–1.

## Render
```
npx remotion render MyComp      # video
npx remotion still MyComp       # single frame
```
Cloud (AWS Lambda): `npx remotion lambda functions deploy` → `npx remotion lambda sites create <entry>` → `npx remotion lambda render MyComp`. Node API equivalents: `deployFunction()`, `deploySite()`, `renderMediaOnLambda()` + poll `getRenderProgress()`.

## Full API reference
The complete official Remotion LLM guidance (every prop, every pattern, verbatim) is in [reference/remotion-llms.md](reference/remotion-llms.md). Read it when you need exact prop names or an edge case not covered above.
