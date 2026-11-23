# Athlete masks

Frame-matched alpha masks generated locally with HyperFrames' `u2net_human_seg`
model, using the same preprocessing as its `remove-background` command.
The original footage stays unchanged. Each mask has the same filename and
aspect ratio as its corresponding frame in `public/seq`.

`scripts/build_subject_masks.mjs` uses the locally cached model and the
HyperFrames native dependencies. It keeps the largest person, refines the
smoky landscape Aerobics shot with a centered crop, and stabilizes that cut
with a three-frame median. Output is lossless WebP with alpha.

Rendering order: footage with continuous viewport shading → large phrases →
matching masked foreground → category headings and links. The foreground reuses the exact
background canvas pixels and matches its neighboring-frame blend, avoiding
colour changes or a delayed silhouette. Type appears only once a matching
mask is ready.
