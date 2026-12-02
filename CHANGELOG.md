# Changelog

## 0.2.0 (2026-12-02)

- `fractal --find TEXT` opens on the view the text names: "Mandelbrot",
  "Julia set", "logistic map", "Lorenz attractor", "Hénon map". If
  nothing matches, it opens as usual and says so.
- `fractal --png FILE [--find TEXT] [--size COLSxROWS]` writes the view
  in real pixels, 10 × 20 to a cell, and exits. No terminal needed.
