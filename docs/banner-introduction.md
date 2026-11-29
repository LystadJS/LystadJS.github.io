# Banner crop and homepage introduction

The photograph's bottom 24–48px gently fades to transparency, revealing the actual page background. The title and scroll link remain outside the image mask and stay fully visible.

Interior personal pages use a shorter banner: `clamp(210px, 32vw, 460px)`, reduced from `clamp(240px, 40vw, 560px)`. The image is anchored at 82% of its height, the bottom of the hand in the current silhouette photograph. This removes the foreground below the hand and reveals more of the sky. The responsive enhanced images and original JPEG fallback are retained, without modifying the photograph.

Only `body[data-page="index"]` uses a full-screen banner (`100svh`, with `100vh` fallback). Its responsive image sizes account for viewport height as well as width, keeping the tall mobile crop sharp. Its navigation overlays the image and remains fixed during scrolling.

On all seven personal pages, the H1 starts 32px below the photograph, matching the Curriculum Vitae page. The homepage uses the profile name as its H1. Eyebrows sit above the H1 and wrap upward. The Research and Code panels use the CV layout for their Updated and Current Work rows. Each panel starts level with the H1 and stacks below the introduction on narrow screens.

The homepage profile, introduction, research sections and footer use the existing IntersectionObserver reveal enhancement. Sections fade into view as they enter the viewport. Content remains visible without JavaScript, unsupported observation APIs, or when reduced motion is requested. The down-arrow is an ordinary anchor to the page content and works without JavaScript.

`tests/academic-layout.spec.mjs` checks interior crop alignment, homepage viewport coverage, title placement, sticky navigation, responsive structure, no-JavaScript content and scroll reveal with both motion preferences. Existing font and layout regressions remain in place.
