# SpritePencilKit

A Swift package providing a pixel-art drawing canvas UIView (like PencilKit, but for pixel sprites). See README.md for the public API overview (`CanvasUIView`, `DocumentController`).

## Building

Swift package, no Xcode scheme. iOS 17+ and visionOS 1+ only — no native macOS support (several files import UIKit unguarded; Mac Catalyst is fine since it builds from the iOS platform).

Verify with:
```
swift build
```

## Structure

- `Sources/SpritePencilKit/DocumentController.swift` — the drawing engine. Owns the `CGContext` the sprite is rendered into, tool state, undo, and a single `Event` enum published over Combine (`onEvent`) that views observe instead of being written to directly. `@Observable`, `@MainActor`.
- `Sources/SpritePencilKit/CanvasUIView.swift` — the `UIImageView` subclass that renders `DocumentController.renderedImage` and handles touch/Pencil input, grids, selection marquee, and the tiled preview (`CAReplicatorLayer`s showing sprite repeats around the canvas for tilemap work).
- `Sources/SpritePencilKit/ZoomableCanvasView.swift` / `ZoomableUIView.swift` — pinch-zoom/pan container around the canvas.
- `Sources/SpritePencilKit/Tools.swift`, `FingerAction.swift` — tool and touch-routing types.
- `Sources/SpritePencilKit/Palette.swift`, `Color.swift`, `ColorComponents.swift`, `UIColor.swift` — color/palette handling, kept separate from `UIColor` since the engine stores raw components.
- `Sources/SpritePencilKit/ContextDataManager.swift`, `CGContext.swift` — raw pixel buffer access into the `CGContext`.

## Conventions

- Data flow is one-directional: `DocumentController` mutates its `CGContext` and re-renders into `renderedImage`; views observe and redraw, never write back to the context directly.
- All engine state changes fan out through `DocumentController.Event`/`onEvent` rather than per-property callbacks.
