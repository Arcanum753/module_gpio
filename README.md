# module_gpio

Опциональный демонстрационный модуль управления GPIO через веб-интерфейс для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core).
/ Optional demo GPIO control module with a web interface for EspModular-Core.

## Features

- Minimal web module for controlling GPIO pins from the browser.
- Parses form arguments `uartstr`/`led1..led4` and applies output states.
- Reading pin state and setting pin mode (INPUT/OUTPUT) according to the module's web form.
- Experimental/demo module: API and functionality may change; `/gpio/ver` is not registered.
- Platforms: ESP8266 and ESP32.
- Environment examples: `esp32-gpio`, `esp8266-gpio`.

## Resources (`core_state`)

Does not publish `core_state` resources and is not available from `module_macros` scenarios.

## Configuration

No config file.

## Web & Terminal

Web page: `gpio.html` (`web/_menu.html`).

HTTP endpoint:

- `POST /gpio` — receive form parameters and apply GPIO states.

Terminal: no dedicated commands.

## Installation

1. Clone this repository into `src/module_gpio` (or run `python python/fetch_modules.py --env esp32-gpio`).
2. Add `+<module_gpio/>` to the target env `src_filter`.
3. Add `src/module_gpio/module_gpio.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

```bash
pio run -e esp32-gpio
pio run -e esp8266-gpio
```

See [`AGENTS.md`](AGENTS.md) for details and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
