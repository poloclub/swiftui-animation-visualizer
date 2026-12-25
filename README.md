# SwiftUI Animation Visualizer

See how SwiftUI's animation options move. Compare curves, springs, transitions and timing modifiers side by side in your browser, then copy the Swift code.

**[Open the live page](https://poloclub.github.io/swiftui-animation-visualizer/)**

[![SwiftUI animation curves compared side by side, each covering the same distance](social.png)](https://poloclub.github.io/swiftui-animation-visualizer/)

## What you can do

- **Compare the curves.** Play `linear`, `easeIn`, `easeOut`, `easeInOut`, `smooth`, `snappy`, `bouncy` and a custom `spring` together. Change the duration or watch in slow motion.
- **Look closer at one curve.** See its motion graph, watch it move, scale, fade and rotate a view, tune the bounce, and copy the Swift code.
- **Swap views with each transition.** `opacity`, `scale`, `slide`, `move`, `push`, `blurReplace`, `combined`, `asymmetric` and `identity`, plus the `numericText` content transition.
- **See what modifiers do.** `delay`, `speed` and `repeatCount`, each on its own track.

## Run it locally

Everything is in `index.html`. There is nothing to install or build: open the file in a browser.

## Add an example

The examples are arrays in the script at the end of `index.html`:

| To add | Edit | Each entry holds |
| --- | --- | --- |
| A curve | `C` | Its name, Bézier points (`p`) or spring bounce (`b`), a description and when to use it |
| A transition | `T` | Its name, Swift code, a description, and a function that styles the arriving and leaving views |
| A modifier | `M` | Its Swift code, a description, and a function that returns the position over time |

Pull requests are welcome.

## How accurate is it?

This page recreates the motion with web code. It does not run SwiftUI.

- Springs use the same duration and bounce math as SwiftUI's [`Spring`](https://developer.apple.com/documentation/swiftui/spring). The presets are set to a bounce of 0 (`smooth`), 0.15 (`snappy`) and 0.3 (`bouncy`).
- `blurReplace` and `numericText` are approximations drawn by eye.
- Check the final feel on a real device.

## License

[MIT](LICENSE)

This is an independent project, not affiliated with or endorsed by Apple. SwiftUI is a trademark of Apple Inc.
