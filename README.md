# qr

[![BloodPkg](https://bloodpkg.org/badge/xxcreepz/blood-qr.svg)](https://bloodpkg.org/pkg/xxcreepz/blood-qr/)

Reads QR codes from pictures, for [Blood](https://github.com/anomalyco/blood). Pure Blood: no C, no FFI and no `needs`.

```blood
let texts = qr.read(gray, width, height)   // one byte per pixel, row by row
```

- Finds several codes in one picture, at any rotation, seen at an angle, and light on dark.
- Versions 1 to 40, all four levels, with error correction. Numeric, alphanumeric, byte (UTF-8, or ISO 8859-1 when it is not) and ECI segments. Kanji segments come out as U+FFFD.
- `qr.decode(modules, size)` reads a grid of modules directly.
- A picture that holds no code gives an empty list; it never fails.

Checked on 52 generated pictures: many sizes, rotations, blur, uneven light, perspective, inverted colours and stains over the code. All 52 were read. It has not been measured against a set of real photographs, and it does not read Micro QR or mirrored codes.

```
blood build qr.tool.main -o readqr && ./readqr sample.png tilted.png
```

```
blood pkg add github:Xxcreepz/blood-qr@v0.1.0 --name qr
```

MIT licensed.
