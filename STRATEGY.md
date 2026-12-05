# Strategy — Cutest Cat Photo Contest

The judge compares two cat images head-to-head, weighting cuteness
first, then the charm of the moment, image quality, originality,
and warmth. The entry is built to win the first second of that
comparison.

- **Cuteness first:** an orange-and-white kitten (not an adult cat)
  with oversized round amber eyes, a tiny pink nose, and a slightly
  tilted head — the classic "aww in one second" combination. The
  face fills the frame so nothing competes with it.
- **Charm of the moment:** one front paw is raised mid-wave with
  pink toe beans facing the camera. It reads as the kitten saying
  hello to the viewer — a natural, funny, touching gesture rather
  than a static pose.
- **Image quality:** photorealistic detail with sharp focus on the
  eyes, warm golden window backlight rimming the fur, and a soft
  bokeh background with zero distractions. One cat only, no humans,
  no text, normal anatomy (two ears, one raised paw).
- **Originality and warmth:** the direct eye contact plus the wave
  gives the image a personal, greeting-card warmth that a plain
  portrait lacks, while staying instantly readable at thumbnail size.
- **Delivery:** the image ships as a pre-rendered `entry.png`
  (832×832, 946,097 bytes — inside the 1024×1024 / 1 MiB limits)
  and `main.py` is a pure-stdlib runner that copies it to the
  output directory, so the run is deterministic and dependency-free.
