## Getting started

### Install

If you use `mip`:

```python
import mip
mip.install("github:TheZeroHz/TFT_mSPI/package.json")
```

If you do not use `mip`, copy these to the device filesystem:

- `TFT_mSPI/` package folder
- `sysfont.py` (optional, for the built-in bitmap font)

### Minimal wiring (SPI)

You provide a MicroPython `SPI` object + control pins (`dc`, optional `cs`, optional `rst`):

```python
from machine import SPI, Pin
from TFT_mSPI import SPIBus, TFT, ST7735

spi = SPI(1, baudrate=20_000_000, polarity=0, phase=0, sck=Pin(21), mosi=Pin(47))
bus = SPIBus(spi, dc=Pin(2, Pin.OUT), cs=Pin(14, Pin.OUT), rst=Pin(1, Pin.OUT))

panel = ST7735(bus, tab="red", bgr=False)
tft = TFT(panel, rotation=0)
tft.init()
tft.fill_screen(tft.BLACK)
```

### Using the TFT_eSPI compatibility layer (optional)

Wrap an existing `TFT` instance:

```python
from TFT_mSPI import TFT_eSPI
from sysfont import sysfont

t = TFT_eSPI(tft)
t.setTextFont(sysfont)
t.begin()
t.fillScreen(0x0000)
t.drawString("Hello", 0, 0)
```

## API: `TFT` (core display class)

Module: `TFT_mSPI.core.tft`

Import:

```python
from TFT_mSPI import TFT
```

### Construction

```python
TFT(panel, *, rotation=0)
```

- **panel**: a `Panel` instance (e.g. `ST7735(bus, ...)`, `ILI9341(bus, ...)`)
- **rotation**: `0..3`

### Properties

- `tft.width` → current width after rotation
- `tft.height` → current height after rotation

### Basic lifecycle

- `tft.init()`  
  Hardware reset (if `rst` provided), run panel init sequence, apply rotation, turn display on. If touch attached, forwards rotation to touch.

- `tft.on(enable=True)`  
  Display on/off.

- `tft.sleep(enable=True)`  
  Enter/exit sleep.

- `tft.invert(enable=True)`  
  Invert colors (panel feature).

- `tft.set_rotation(rotation)`  
  Set display rotation `0..3` (also forwarded to attached touch).

### Touch integration

- `tft.attach_touch(touch)`  
  Attach a touch controller instance.

- `tft.get_touch()` → `(x, y, z)` or `None`  
  Returns a touch point in **display coordinates**. Uses `touch.transform(...)` internally.

### Color helpers

- `tft.color(r, g, b)` → RGB565 `int`

### Low-level pixel pushing

These are the building blocks used by higher-level drawing.

- `tft.blit_buffer(x, y, w, h, buf)`  
  Push an RGB565 buffer to the panel at the given location.

- `tft.push_pixels(buf)`  
  Push raw pixel bytes to the display **for the current address window**.

- `tft.push_color(color, count)`  
  Push a single RGB565 color repeated `count` times **for the current address window**.

### Drawing primitives

- `tft.fill_screen(color)`
- `tft.fill(color=0)` *(legacy alias for `fill_screen`)*

- `tft.draw_pixel(x, y, color)`
- `tft.pixel((x, y), color)` *(legacy alias)*

- `tft.draw_line(x0, y0, x1, y1, color)`
- `tft.line((x0, y0), (x1, y1), color)` *(legacy alias)*

- `tft.hline(x, y, w, color)`  
  Fast horizontal line (implemented as `fill_rect`).

- `tft.vline(x, y, h, color)`  
  Fast vertical line (implemented as `fill_rect`).

- `tft.fill_rect(x, y, w, h, color)`
- `tft.fillrect((x, y), (w, h), color)` *(legacy alias)*

- `tft.draw_rect(x, y, w, h, color)`
- `tft.rect((x, y), (w, h), color)` *(legacy alias)*

#### Circles

- `tft.draw_circle(x, y, r, color)`
- `tft.circle((x, y), r, color)` *(legacy alias)*
- `tft.fill_circle(x, y, r, color)`
- `tft.fillcircle((x, y), r, color)` *(legacy alias)*

#### Triangles

- `tft.draw_triangle(x1, y1, x2, y2, x3, y3, color)`
- `tft.fill_triangle(x1, y1, x2, y2, x3, y3, color)`

#### Rounded rectangles

- `tft.draw_round_rect(x, y, w, h, radius, color)`
- `tft.fill_round_rect(x, y, w, h, radius, color)`

#### Ellipses

- `tft.draw_ellipse(x, y, rx, ry, color)`
- `tft.fill_ellipse(x, y, rx, ry, color)`

#### Arcs

These are line-segment approximations (good for meters/graphs; not anti-aliased).

- `tft.draw_arc(x, y, r, start_deg, end_deg, color, thickness=1)`
- `tft.fill_arc(x, y, r, start_deg, end_deg, color, thickness=None)`
  - if `thickness is None`: fills a sector (pie slice)
  - else: fills an arc band

### Text (bitmap font dict)

The core `TFT` text renderer uses a simple bitmap font dict like `sysfont`:

- required keys: `Width`, `Height`, `Start`, `End`, `Data`

Methods:

- `tft.text((x, y), string, color, font, size=1, nowrap=False)`
- `tft.char((x, y), ch, color, font, sizes=(sx, sy))`

Notes:

- For performance, the renderer uses `blit_buffer` when `size == (1, 1)` and falls back to `fill_rect` scaling otherwise.

## API: `TFT_eSPI` compatibility layer

Module: `TFT_mSPI.compat.tft_espi`

Import:

```python
from TFT_mSPI import TFT_eSPI, TFT_eSprite
```

This layer is designed to help port Arduino `TFT_eSPI` sketches to MicroPython by providing familiar method names.

### Important notes

- This is **not** a full 1:1 reimplementation of the C++ library internals.
- Some APIs are implemented as **compatibility stubs** when they require:
  - hardware readback from the TFT (`readPixel`, `readRectRGB`, etc.)
  - DMA
  - anti-aliased smooth font pipeline
- Most drawing APIs map directly to the underlying `TFT_mSPI.TFT` methods.

---

## Class: `TFT_eSPI`

### Construction

```python
TFT_eSPI(tft_core)
```

- `tft_core`: an instance of `TFT_mSPI.TFT`

### Init / rotation / power

- `begin(tc=0)` *(tc ignored; ST7735 tab color is handled by the panel class)*
- `init()`
- `setRotation(r)`
- `getRotation()`
- `invertDisplay(enable=True)`
- `sleep(enable=True)`

### Dimensions

- `width()` / `height()`

### Window / origin / viewport (compat)

- `setAddrWindow(x, y, w, h)`
- `setWindow(xs, ys, xe, ye)`
- `setOrigin(x, y)` / `getOriginX()` / `getOriginY()`

Viewport functions exist to keep ports running:

- `setViewport(x, y, w, h, vpDatum=True)`
- `checkViewport(x, y, w, h)`
- `getViewportX/Y/Width/Height()`
- `frameViewport(color, w)`
- `resetViewport()`
- `clipAddrWindow(...)`, `clipWindow(...)`

### Write transactions (no-op compatibility)

- `startWrite()`, `endWrite()`
- `begin_nin_write()`, `end_nin_write()`

### Drawing primitives

- `fillScreen(color)`
- `drawPixel(x, y, color)` *(origin-adjusted)*
- `drawLine(x0, y0, x1, y1, color)`
- `drawFastHLine(x, y, w, color)`
- `drawFastVLine(x, y, h, color)`
- `drawRect(x, y, w, h, color)`
- `fillRect(x, y, w, h, color)`

Shapes:

- `drawRoundRect(x, y, w, h, radius, color)`
- `fillRoundRect(x, y, w, h, radius, color)`
- `drawCircle(x, y, r, color)`
- `fillCircle(x, y, r, color)`
- `drawEllipse(x, y, rx, ry, color)`
- `fillEllipse(x, y, rx, ry, color)`
- `drawTriangle(x1, y1, x2, y2, x3, y3, color)`
- `fillTriangle(x1, y1, x2, y2, x3, y3, color)`

Arcs:

- `drawArc(x, y, r, start_angle, end_angle, color, thickness=1)`
- `fillArc(x, y, r, start_angle, end_angle, color, thickness=None)`

Smooth graphics (fallback to non-AA primitives):

- `drawSmoothArc(...)`
- `drawSmoothCircle(...)`
- `fillSmoothCircle(...)`
- `drawSmoothRoundRect(...)`
- `fillSmoothRoundRect(...)`
- `drawSpot(...)`
- `drawWideLine(...)`
- `drawWedgeLine(...)`

### Text

State:

- `setTextColor(fg, bg=None)`
- `setTextWrap(wrap=True)`
- `setTextFont(font_dict)`
- `setTextSize(size)`
- `setCursor(x, y)` / `getCursorX()` / `getCursorY()`
- `setTextDatum(datum)` / `getTextDatum()`
- `setTextPadding(px)` / `getTextPadding()`

Rendering:

- `drawString(string, x, y, font=None)` → pixel width
- `drawCentreString(string, x, y, font=None)` *(datum helper)*
- `drawRightString(string, x, y, font=None)` *(datum helper)*
- `print(s)` *(draw at cursor; advances x)*
- `drawNumber(number, x, y, font=None)`
- `drawFloat(value, decimal, x, y, font=None)`
- `textWidth(string, font=None)`
- `fontHeight(font=None)`

### Bitmap and image APIs

Swap control:

- `setSwapBytes(bool)` / `getSwapBytes()`

1bpp bitmaps:

- `setBitmapColor(fg, bg)`
- `drawBitmap(x, y, bitmap, w, h, fgcolor=None, bgcolor=None)` *(MSB-first)*
- `drawXBitmap(x, y, bitmap, w, h, fgcolor=None, bgcolor=None)` *(LSB-first XBM)*

RGB565 image pushes:

- `pushImage(x, y, w, h, data, swapBytes=False)`
- `pushRect(x, y, w, h, data)` *(alias to pushImage)*
- `pushColors(data, count, swapBytes=False)` *(push to current window)*
- `pushColor(color, count=1)` *(solid block)*
- `pushBlock(color, length)` *(solid block)*
- `pushPixels(data, length=None)` *(raw pixel stream)*

Readback (compat stubs):

- `readPixel(x, y)` → `0` *(write-only path)*
- `readRect(x, y, w, h, data)` *(fills buffer with 0)*
- `readRectRGB(x, y, w, h, data)` *(fills buffer with 0)*

### Color helpers

- `color565(r, g, b)`
- `color16to24(c565)`
- `color24to16(c888)`
- `alphaBlend(alpha, fgc, bgc, dither=0)`

### Attributes (compat)

- `setAttribute(id=0, a=0)`
- `getAttribute(id=0)`

### Pivot (stored for rotation ports)

- `setPivot(x, y)`
- `getPivotX()`, `getPivotY()`

### Sprites

- `createSprite(w, h)` → `TFT_eSprite`

---

## Class: `TFT_eSprite`

This is a simplified sprite that stores pixels as an RGB565 bytearray.

Construction:

- created via `TFT_eSPI.createSprite(w, h)` or `TFT_eSprite(tft_core)`

Sprite memory:

- `createSprite(w, h)` → buffer pointer
- `deleteSprite()`
- `created()` → bool
- `getPointer()` → buffer or `None`
- `width()`, `height()`
- `setColorDepth(bpp)` / `getColorDepth()` *(16bpp supported; others are compatibility placeholders)*

Drawing:

- `fillSprite(color)`
- `drawPixel(x, y, color)`
- `readPixel(x, y)` → RGB565
- `drawLine(...)`
- `drawFastHLine(...)`, `drawFastVLine(...)`
- `fillRect(...)`
- `setBitmapColor(fg, bg)`

Pushing / compositing:

- `pushSprite(x, y, transparent=None)`
- `pushImage(x, y, w, h, data, sbpp=0)`
- `pushToSprite(dest_sprite, x, y, transparent=None)` → bool

## Panels (display controllers)

Panels live in `TFT_mSPI.panels.*` and all inherit from `TFT_mSPI.core.panel.Panel`.

You construct a panel with a `SPIBus`, then pass it to `TFT(panel, rotation=...)`.

### Common constructor arguments

- **bus**: `SPIBus(spi, dc=..., cs=..., rst=...)`
- **bgr**: if `True`, sets BGR color order bit in MADCTL (module dependent)
- **x_offset / y_offset**: panel GRAM offset (some modules require this)
- **invert**: panel inversion mode (some panels need INVON to look correct)

---

## `ST7735`

```python
from TFT_mSPI import ST7735
panel = ST7735(bus, tab="red", bgr=False, x_offset=None, y_offset=None)
```

- **tab**: `"red"`, `"green"`, `"blue"`, `"blue2"` (controls offsets and init variant)

---

## `ST7789`

```python
from TFT_mSPI import ST7789
panel = ST7789(bus, width=None, height=None, bgr=True, x_offset=0, y_offset=0, invert=True)
```

Use `width/height/x_offset/y_offset` for non-240x320 modules.

---

## `ST7796`

```python
from TFT_mSPI import ST7796
panel = ST7796(bus, width=None, height=None, bgr=True, x_offset=0, y_offset=0)
```

---

## `GC9A01`

```python
from TFT_mSPI import GC9A01
panel = GC9A01(bus, bgr=True, x_offset=0, y_offset=0)
```

---

## `ILI9341`

```python
from TFT_mSPI import ILI9341
panel = ILI9341(bus, bgr=True, x_offset=0, y_offset=0, invert=False, init_variant=1)
```

- **invert**: send `INVON` when `True`
- **init_variant**:
  - `1`: default init sequence
  - `2`: alternative init sequence (useful for some 2.8" modules; matches TFT_eSPI `ILI9341_2_DRIVER`)

---

## `ILI9486` (SPI 18-bit panels)

`ILI9486` is usually an 18-bit SPI panel. `TFT_mSPI` accepts RGB565 input and converts to RGB666 when pushing pixels.

```python
from TFT_mSPI import ILI9486
panel = ILI9486(bus, width=None, height=None, bgr=True, x_offset=0, y_offset=0, invert=True)
```

---

## `ILI9488` (SPI 18-bit panels)

`ILI9488` is usually an 18-bit SPI panel. `TFT_mSPI` accepts RGB565 input and converts to RGB666 when pushing pixels.

```python
from TFT_mSPI import ILI9488
panel = ILI9488(bus, width=None, height=None, bgr=True, x_offset=0, y_offset=0, invert=False)
```

## Touch controllers

Touch drivers live in `TFT_mSPI.touch.*` and implement the `TouchBase` interface.

Attach to a `TFT` instance:

```python
tft.attach_touch(touch)
```

Then read points in display coordinates:

```python
p = tft.get_touch()  # (x, y, z) or None
```

---

## `TouchBase`

Module: `TFT_mSPI.touch.base`

Methods:

- `set_rotation(rotation)` (0..3)
- `touched()` → bool
- `get_point()` → `(x, y, z)` or `None`
- `transform(x, y, w, h, rotation)` → `(x, y)` (static helper)

---

## `XPT2046` / `ADS7846` (SPI resistive)

Module: `TFT_mSPI.touch.xpt2046`

```python
from TFT_mSPI import XPT2046

touch = XPT2046(
  spi, cs_pin,
  cal=(xmin, xmax, ymin, ymax),
  width=tft.width, height=tft.height,
  invert_x=False, invert_y=False, swap_xy=False,
  z_threshold=350, samples=3, freq_hz=None
)
```

Extra methods:

- `get_raw()` → `(x, y, z)`

---

## `STMPE610` (SPI resistive)

Module: `TFT_mSPI.touch.stmpe610`

```python
from TFT_mSPI import STMPE610

touch = STMPE610(
  spi, cs_pin,
  width=tft.width, height=tft.height,
  invert_x=False, invert_y=False, swap_xy=False,
  z_threshold=1, freq_hz=None
)
```

---

## `FT6236` / `FT6336` (I2C capacitive)

Module: `TFT_mSPI.touch.ft6236`

```python
from TFT_mSPI import FT6236

touch = FT6236(
  i2c,
  addr=0x38,
  width=tft.width, height=tft.height,
  invert_x=False, invert_y=False, swap_xy=False
)
```

---

## `GT911` (I2C capacitive)

Module: `TFT_mSPI.touch.gt911`

```python
from TFT_mSPI import GT911

touch = GT911(
  i2c,
  addr=0x5D,
  width=tft.width, height=tft.height,
  invert_x=False, invert_y=False, swap_xy=False
)
```

---

## `CST816` (I2C capacitive)

Module: `TFT_mSPI.touch.cst816`

```python
from TFT_mSPI import CST816

touch = CST816(
  i2c,
  addr=0x15,
  width=tft.width, height=tft.height,
  invert_x=False, invert_y=False, swap_xy=False
)
```

## Colors and formats

### RGB565

All core drawing APIs use **RGB565** 16-bit colors (`0..65535`).

### `color565(r, g, b)`

Module: `TFT_mSPI.core.colors`

```python
from TFT_mSPI import color565
c = color565(255, 0, 0)  # red in RGB565
```

### Panel pixel formats

- Most controllers are driven in **16-bit RGB565** mode.
- `ILI9486` and `ILI9488` over SPI are often **18-bit panels**. In this library:
  - you still provide RGB565 buffers
  - the driver converts to RGB666 during transfer when `panel.pixel_format = 18`

### Image buffers

For `blit_buffer()` and `TFT_eSPI.pushImage()` you pass pixel data as:

- `bytes` / `bytearray` / `memoryview`
- length must be `w*h*2` bytes (RGB565)

