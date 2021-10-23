## Why do we call `gl.clear()`?

Every time you call `drawArray()`, the canvas refreshes so there is no need to `clear()` the contents before drawing. `clear()` communicates to the GPU that the allocated buffer can be garbage collected? When a browser renders a WebGL canvas, it takes the draw buffer and composites it with the rest of the website. It then `clear()`s the buffer so it can be cleaned up. Until the buffer is drawn to again, the website will use the last available rendering and keep displaying it on the page. If you set `preserveDrawingBuffer` to true, the HTML compositor will always generate a new rendering for each compositor pass. This can lead to performance issues.

## What is premultipliedAlpha?

It is a boolean setting when creating a WebGL context. When you place a transparent pixel in front of an opaque pixel, the formula for calculating the final color is:

`(r * alpha, g * alpha, b * alpha) + (r * (1 - alpha), g * (1 - alpha), b * (1 - alpha))`

Let's say the transparent pixel is completely transparent (`alpha=0`), the above equation will be:

`(0, 0, 0) + (r, g, b) = (r, g, b)`

The opaque pixel color will be displayed because the transparent pixel does not affect it. Let's say the front pixel is totally opaque:

`(r, g, b) + (0, 0, 0) = (r, g, b)`

This time the front pixel will be displayed because it is completely opaque and no color will bleed through from underneath. Now let's assume the front pixel has an `alpha` (also called `opacity` or `transperancy`) of 50% or 0.5:

`(.5r, .5g, .5b) + (.5r, .5g, .5b) = (r, g, b)`

The front pixel color will be multiplied down or darkened by 50% and the back pixel will be multiplied down and darkened by 50%, then they will be added to form a brighter final color that is a mix of their respective `r, g, b` values.

Now, for what I think is performance reasons, OpenGL and WebGL can `premultiply` the `r, g, b` values by `alpha` so when we place a WebGL canvas above another color like the webpage background, we only need to perform multiplication on the background pixels and add:

`(pre-r, pre-g, pre-b) + (r * (1 - alpha), g * (1 - alpha), b * (1 - alpha))`

## Why a WebGL loop execution time is independent of iterations

https://stackoverflow.com/questions/56840603/glsl-while-loop-performance-is-independent-from-work-done-inside-of-it