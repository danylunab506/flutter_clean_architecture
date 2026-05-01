# Performance and Jank

What jank is, the 16ms rule, UI thread vs Raster thread, `RepaintBoundary`, `ListView.builder`, image caching, and how to use DevTools to find the culprit.

> **Note:** there is overlap with [`../interview_questions_advanced.md`](../interview_questions_advanced.md), which covers DevTools and rebuild tracking from the perspective of this project. This file is the broader conceptual reference.

---

## Basic

**1. What is jank?**

> Jank is when the app drops below the target frame rate (60fps on most devices, 120fps on newer ones) and the user perceives stutter, dropped frames, or sluggish scrolling. At 60fps each frame must complete in less than ~16ms; at 120fps, less than ~8ms. Anything above the budget shows up as a red bar in the DevTools Performance flame chart.

---

**2. What's the difference between the UI thread and the Raster thread?**

> The **UI thread** runs your Dart code: building widgets, BLoC logic, animations, gestures. The **Raster thread** (formerly "GPU thread") takes the layer tree the UI thread produces and converts it into pixels using Skia or Impeller.
> - UI > 16ms → too much Dart work (heavy `build`, big computation, parsing).
> - Raster > 16ms → too much rendering work (`saveLayer`, complex shaders, big un-cached images, heavy `BackdropFilter`).
> The fix for each is different — debug the right one.

---

**3. What does `RepaintBoundary` do?**

> It tells Flutter to put its subtree into its own layer, so when the subtree changes it can repaint *only that area* instead of repainting the parent. Conversely, when the parent changes, the boundary's cached layer is reused. Useful for animated widgets sitting in a static layout, or for items in a long list that change independently of their neighbors.

---

**4. When does `RepaintBoundary` actually help, and when does it hurt?**

> It helps when the inside of the boundary changes often and the outside is stable (or vice-versa). It hurts when the boundary is around content that always rebuilds together with its parent — you've added a layer for nothing, and layer composition is not free. The official advice: don't sprinkle `RepaintBoundary` everywhere. Profile first; add it where the flame chart shows costly repaints.

---

**5. Why use `ListView.builder` instead of `ListView`?**

> `ListView` builds *every* child up front. With 1,000 items, you build 1,000 widgets to show maybe 10 on screen — wasted memory and time. `ListView.builder` is lazy: it only builds the visible items plus a small buffer, recycling them as the user scrolls. Same for `GridView.builder`, `PageView.builder`, `SliverList` with `SliverChildBuilderDelegate`. The lazy variant is the default choice for any list backed by a collection.

---

**6. What is `const` and why does it matter for performance?**

> A `const` constructor produces a canonical, compile-time instance — Flutter can compare these by *identity* and skip rebuilding their subtrees when the parent rebuilds. Adding `const` to a widget that doesn't depend on runtime state is the cheapest optimization in Flutter: just a keyword, measurable wins on rebuild-heavy screens. Lints (`prefer_const_constructors`) flag them automatically.

---

## Intermediate

**7. How do you find which widget is rebuilding too often?**

> Open Flutter DevTools → Performance → enable "Track widget rebuilds". The Inspector now highlights widgets that rebuilt on each frame; the timeline counts rebuilds per widget per frame. Alternatively, set `debugRepaintRainbowEnabled = true` in `main` for a debug build — every repaint paints a different color, so widgets that flash through colors on every frame are repainting unnecessarily. Once you find the culprit, the fix is usually `const`, splitting the widget so the unchanging part is hoisted out, or moving the listener to a `BlocSelector` / `BlocBuilder` with `buildWhen`.

---

**8. You have a screen that shows a list and a heavy header. Scrolling stutters. Where do you look?**

> First, separate the threads in DevTools. If the UI thread is fine but Raster spikes, the rendering is the problem — check for: large images without caching, `BackdropFilter`, expensive shadows, complex `ClipPath`, lots of `saveLayer` calls (transparency on big subtrees triggers it). If the UI thread spikes during scroll, the problem is rebuilds — check for parent rebuilds bringing the whole list with them, missing `const`, or per-item logic that does work in `build()`. A `RepaintBoundary` around each list item is often the right fix when raster is the bottleneck.

---

**9. How do you cache and preload images efficiently?**

> Use `CachedNetworkImage` (from `cached_network_image`) instead of `Image.network` — it caches to disk and memory and has a placeholder/error builder. For local assets, Flutter already caches decoded images in memory; help it by setting `cacheHeight` / `cacheWidth` to the actual display size so it doesn't keep a 4K-decoded image around for a 100×100 thumbnail. For preloading before transition: `precacheImage(imageProvider, context)` in `didChangeDependencies` so the image is in cache by the time the screen renders.

---

**10. When do you use `compute()` for performance?**

> When you have a CPU-bound function that takes more than ~10ms — JSON parsing of large payloads, image processing, encryption, compression, hashing. Wrap the call: `final result = await compute(_parseTeamMembers, jsonString);`. The function and its argument must be sendable across isolates, so move parsing logic to a top-level function (no closures over UI state). For everything async-but-cheap (a network call, a small JSON parse), `compute` adds more overhead than it saves.

---

## Advanced

**11. The Performance Overlay shows a green UI graph and a red Raster graph. What does that tell you?**

> Dart code is fine; the bottleneck is in rendering. Likely culprits:
> - **Image decoding** — `Image.network` decoding a huge image on the UI thread (decoding for some operations actually happens on the UI thread before handoff). Set `cacheWidth`/`cacheHeight`.
> - **`saveLayer`** — semi-transparent overlays, `Opacity` over a large subtree, certain blend modes. Replace with `FadeTransition` (operates on the layer compositor) or use `Container.color` instead of `Opacity` when possible.
> - **Shader compilation jank** — first-time use of a shader compiles it on-thread. Solve with shader warm-up (`flutter build ... --dart-define=...` or `cacheProgram` patterns).
> - **Big `BackdropFilter`** — blur on a big area is expensive; clip to the smallest possible region.

---

**12. Explain how Flutter renders a frame end-to-end.**

> 1. **Begin frame** — vsync fires; the engine schedules a frame.
> 2. **Build** — `build()` runs on the UI thread; `Element` tree is reconciled with the new `Widget` tree.
> 3. **Layout** — `RenderObject` tree computes sizes and positions (constraints flow down, sizes flow up).
> 4. **Paint** — render objects record drawing commands into a `Layer` tree.
> 5. **Composite** — the layer tree is sent to the Raster thread.
> 6. **Raster** — Skia/Impeller turns the layer tree into pixels and submits to the GPU.
> 7. **End frame** — buffer is swapped, vsync repeats.
> Steps 2–4 are the UI thread. Step 6 is the Raster thread. They run in parallel for adjacent frames (frame N+1's build can happen while frame N is rastering).

---

**13. Impeller vs Skia — what's the practical impact?**

> Impeller is Flutter's newer rendering engine, default on iOS since Flutter 3.10 and rolling out to Android. It precompiles shaders at build time, eliminating the first-frame shader compilation jank Skia is famous for. Trade-offs: some advanced effects render slightly differently; some custom shaders need adjustment; debugging tools are still catching up. For most apps you don't need to do anything — it's just faster on first launch and during animations that previously triggered shader compilation.

---

**14. You're already using `ListView.builder` and `const` everywhere, and the list still drops frames during fast scroll. Next steps?**

> - Add `RepaintBoundary` per item — common for items with images or per-item animations.
> - Set explicit `itemExtent` (or `prototypeItem`) so Flutter doesn't measure each item; saves layout work during scroll.
> - Check that item builders aren't doing work — no `Provider.of<...>(listen: true)`, no synchronous DB reads, no `Image.network` without cache.
> - If items are media-heavy, lazy-load below-the-fold (don't decode images until the item is close to the viewport).
> - As a last resort, switch to `Sliver`-based scrollables (`CustomScrollView` with `SliverList`) — same lazy semantics but more control over the scroll loop.

---

**15. How does `debugRepaintRainbowEnabled` actually work and what's the gotcha?**

> When enabled, Flutter wraps each repaint in a different color rotation; you literally see the boundary of every repainted region cycle through a rainbow. The gotcha: it only paints in *debug* mode and the cost itself can mask the real performance problem. Use it to identify *what* is repainting, not *how slow* it is. For real performance numbers, profile in profile mode (`flutter run --profile`).
