# flutter-fluid-tab

A Flutter tab bar where a ball hops to the tab you tap and the bar dents under it like a trampoline. One file, no packages.

<p align="center">
  <img src="https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExZHdob3B6azk3djgybzFrMmtncmY5OTYzbWZtb3duMjM5YXQ0bXJkbyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/2tjSKFU9iT81zbWU9F/giphy.gif" alt="Bouncing ball tab animation running on a phone" width="300">
</p>

## How it works

<p align="center">
  <img src="docs/fluid-tab-explained.gif" alt="Behind the scenes: the tab bar taken apart into curves, springs and timing" width="720">
</p>

The whole effect is **2 cubic Béziers, 5 timing curves and 1 file** (`lib/main.dart`). Here is the clip above, one scene at a time.

### 1. 700 ms

One tap runs for 700 ms. Slowed down, it is three things moving: a ball, a dent in the bar, and the icons.

### 2. A rectangle and a circle

It starts as a plain white `Rect` across the bottom 20% of the screen, and a pink circle with a 20 px radius. Nothing fancy yet.

### 3. Two Bézier curves

The dent is two cubic Bézier curves (a curve steered by two invisible "handles" called control points) meeting at the bottom.

<p align="center">
  <img src="docs/dent-anatomy.png" alt="Dent anatomy: two Bézier curves, 0.35 of screen width wide and 0.04 of screen height deep" width="640">
</p>

| Part | Value |
| --- | --- |
| Dent width | `0.35 ×` screen width |
| Dent depth | `0.04 ×` screen height |
| Upper handles | `0.14 ×` dent width from the centre, on the bar line |
| Lower handles | `0.26 ×` dent width from the centre, at full depth |

The two curves are drawn into one path with the rectangle, then intersected with it, so the dent is carved out of the bar.

### 4. Control points

The dent does not just scale up. Every point slides from "flat" to "dented" with one number, `progress` from 0 to 1, using `Offset.lerp` (lerp means "blend between two points by a fraction"). At 0 all handles sit on the bar line; at 1 they are in the positions above.

### 5. A spring: `1 − e^(−8t) · cos(6t)`

`progress` is driven by a custom curve, `StifferCurve`:

```dart
return -math.pow(math.e, -t * 8) * math.cos(t * 6) + 1;
```

Think of a cosine wave (the wobble) inside a shrinking envelope (`e^(−8t)`, the damping). It overshoots by about **3.1%** at `t ≈ 0.37`, then settles at 1. That small overshoot is what makes the bar feel elastic instead of animated.

The width wobbles too. `easeDentWidth` adds a sine oscillation that fades out as progress reaches 1, so the dent starts narrow, breathes, and lands at full width.

### 6. Five layers, one tap

<p align="center">
  <img src="docs/timing.png" alt="Timeline of the five animation layers over 820 ms" width="720">
</p>

| Layer | Starts | Lasts | Curve |
| --- | --- | --- | --- |
| Ball x | 0 ms | 250 ms | `Curves.easeOutQuad` |
| Ball y (the hop) | 0 ms | 250 ms | flattened sine, peaks 44% of the way |
| Dent depth | 200 ms | 500 ms | `StifferCurve` |
| Dent width | 200 ms | 500 ms | `easeDentWidth(StifferCurve)` |
| Icon lift (35 px) | 0 ms | 400 ms | `Curves.easeOutBack` |

The 200 ms delay is the trick. The ball is already landing when the bar starts to give, so it reads as cause and effect. The hop uses `sin(πx) · (1 − 0.5x)`, a sine flattened on the way down, so the ball peaks early (44%) and drops in fast.

### 7. Putting it together

| Piece | Flutter |
| --- | --- |
| Bar | `Rect` + `Path.combine(PathOperation.intersect, …)` |
| Dent | 2 × `cubicTo` |
| Ball | `canvas.drawCircle` |
| Icons | `Row` of 5 with `AnimatedContainer` |
| Motion | 2 `AnimationController`s and 1 `Future.delayed` |

Built 31 Aug to 1 Sep 2024: [rectangle and circle](https://github.com/amalChandran/flutter-fluid-tab/commit/2e6459ce01656935fa2586c6e108c0cea6bf743b), [Bézier dent](https://github.com/amalChandran/flutter-fluid-tab/commit/4c3278f3ed9d154780151b42074fa2fbad1dfdc8), [ball motion](https://github.com/amalChandran/flutter-fluid-tab/commit/fe1c5703025567a22978d5922209f5212741833a).

Want to see the control points live? Set `isDevModeOn = true` in `CurvedPainter`.

## Quick start

```sh
cd flutterfuildtab
flutter pub get
flutter run
```

## Read more

- Blog: [Creating a dynamic tab animation with a bouncing ball](https://medium.com/flutterfx/flutter-tutorial-creating-a-dynamic-tab-animation-with-a-bouncing-ball-038942ab5f9d)
- This was Day 1 of a [7-day Flutter animation challenge](https://codinglollypop.medium.com/7-days-of-flutter-fun-a-visual-journey-through-animations-4caeb556403e).

https://github.com/user-attachments/assets/57e99d5b-cb91-4c8b-9207-9b01a17809ae

## Help wanted

- Test on different screen sizes
- Performance improvements
- New features

MIT License.
