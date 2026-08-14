# waveshare_pico_lcd_114

Klin **board pack** for [Waveshare Pico-LCD-1.14](https://www.waveshare.com/wiki/Pico-LCD-1.14)
(ST7789, **240×135**, 4-wire SPI shield on the Pico header).

Pin map uses **Pico GP numbers** — fits Raspberry Pi Pico / Pico 2 and
Pico-form-factor hosts (e.g. Waveshare ESP32-S3-Pico silkscreen).  
Display driver path in `@v0.1.0` is [`machine_rp`](https://github.com/klin-lang/machine_rp)
(SPI + DMA). ESP-S3 SPI twin = later tag.

Distinct from the integrated LCD on
[`waveshare_rp2350_lcd_096`](https://github.com/klin-lang/waveshare_rp2350_lcd_096)
(ST7735S 160×80 on-board).

## Status (`@v0.1.0`)

| API | Notes |
|---|---|
| `pins` | DC/CS/CLK/MOSI/RST/BL + KEY/joystick GP map |
| `lcd_out` / `lcd_out_rp2350` | ST7789 init + SPI1 + DMA |
| `fill` / `fill_rect` / `hline` / `vline` / `pixel` | RGB565 Waveshare-endian |
| `backlight` | GP13 |
| Font / sprites / S3 SPI | **Out of scope** (later) |

`version()` → `1`.

## Requirements

- Klin compiler
- [`machine_rp`](https://github.com/klin-lang/machine_rp) `@v0.11.0`
- `arm-none-eabi-gcc` for examples

## Usage (RP2040 Pico)

```klin
import "github/klin-lang/waveshare_pico_lcd_114" board

fn main() {
  let lcd = board.lcd_out(125000000, 10000000)
  lcd.backlight(true)
  lcd.fill(board.color_red())
}
```

```sh
klin get github/klin-lang/waveshare_pico_lcd_114@v0.1.0
klin get github/klin-lang/machine_rp@v0.11.0
```

Pico 2 / RP2350: call `lcd_out_rp2350` instead.

## Contract

- No Klin GC / hidden heap — pixel path is SPI (+ explicit DMA channel 0).
- `peri_clk_hz` / `spi_baud_hz` are caller-supplied (no hidden clock tree).
- Window offsets (40, 53) are Waveshare landscape constants — documented, not magic.

## Examples

| Dir | What |
|---|---|
| `examples/backlight` | Blink BL |
| `examples/lcd_fill` | Cycle solid colors |
| `examples/lcd_rects` | Rectangles |
| `examples/smoke` | Host emit-c (pins/version only) |
