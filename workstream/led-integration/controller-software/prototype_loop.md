# LED Integration — Prototype Loop: Polling a Local Rails Instance for the Demo

**Summary:** The prototype loop shows the state of one parking space on an LED display. A local Parkit instance on a laptop (localhost) answers a simple request for one space. A controller (Interstate 75 W) asks Parkit every 10 seconds and redraws the display only when the answer changed. A reservation made in the browser appears on the display within about 10 seconds. The document describes what was built, how it works and its limits. How to run the demo is in the [demo instruction](demo-instruction.md). The step to the real Parkit is a separate plan: Productizing the loop (next spec).

> **The demo has no security.** The test endpoint needs no key, uses plain HTTP and is open to everyone in the local network. It runs only on a laptop, with test data, and is never committed or deployed. Security is planned in a separate security spec.

---

## Contents

1. [Goal and setup](#1-goal-and-setup)
2. [What was built](#2-what-was-built)
3. [The loop](#3-the-loop)
4. [Parkit side](#4-parkit-side)
5. [Controller side](#5-controller-side)
6. [Result and limits](#6-result-and-limits)

---

## 1. Goal and setup

Goal: show that a reservation made in Parkit (locally) appears on the LED display within about 10 seconds, without any action on the display or the controller.

```mermaid
flowchart LR
    U["Person with a browser"] -->|"creates or cancels a reservation"| R["Parkit (Rails)<br/>on a laptop"]
    R --- D[("Local PostgreSQL")]
    C["Interstate 75 W<br/>controller"] -->|"GET /led_test/42<br/>every 10 s"| R
    C -->|"draws"| M["LED display<br/>128 x 64 px"]
```

| Part | Setup in the demo |
|---|---|
| Parkit | Rails application on a laptop, started with `bin/rails server -b 0.0.0.0` so that it accepts connections from the network. Local PostgreSQL database |
| Test data | The local database is filled by the Parkit seed (parking spaces 1 to 8). A local script `tmp/demo_setup.rb` replaces them by spaces with the real numbers 42 and 45 to 51 and makes one user with a car an admin. The script is in the [`demo_instruction.md`](../controller-software/demo_instruction.md) (demo-instruction.md#3-test-data). It is not part of the repository (`tmp/` is ignored by Git) |
| Network | A phone hotspot on 2.4 GHz. The laptop and the controller join it. The laptop has an address in this network |
| Controller | Interstate 75 W, MicroPython, code uploaded over USB with the MicroPico plugin |
| Display | One LED display, 128 x 64 pixels in the controller code |

## 2. What was built

**In Parkit** (two changes, no database migration, nothing is written to the database):

| Change | File | What it is |
|---|---|---|
| Route | `config/routes.rb` | `get '/led_test/:number', to: 'led_test#show'` |
| Controller | `app/controllers/led_test_controller.rb` | Reads one parking space and its current reservation and returns three fields as JSON |

Parkit models used, read-only: `ParkingSpot`, `Reservation` (scope `active_on_date`), `Vehicle`.

**On the controller:** the existing drawing code (font, logo, `show_parking()`) was extended with the Wi-Fi connection, the request to Parkit and the polling loop (section 5). The code is in the controller repository in two versions with the same behaviour: `demo/` (split into modules and classes) and `demo-single-file/` (the team's single `main.py` with the demo changes).

## 3. The loop

```mermaid
flowchart TD
    A(["Controller starts"]) --> C["Connect to Wi-Fi"]
    C --> D["Request /led_test/42"]
    D --> E{"Response OK<br/>(HTTP 200)?"}
    E -->|"No"| F["Print the error,<br/>keep the current picture"]
    E -->|"Yes"| G{"Data changed since<br/>the last drawing?"}
    G -->|"Yes"| H["Redraw the display"]
    G -->|"No"| I["Do nothing"]
    H --> J["Wait 10 seconds"]
    I --> J
    F --> J
    J --> D
```

| Rule | Description |
|---|---|
| Interval | The controller waits 10 seconds after each request (`time.sleep(10)`). In the worst case a change in Parkit shows after about 10 seconds plus the duration of the request and of the drawing. The time was not measured. If requests fail, the display keeps the old picture. 10 seconds were chosen so that a change shows quickly in the demo |
| Start | Nothing is drawn until the first valid answer. The display stays blank while Wi-Fi is connecting (see section 6) |
| Wi-Fi | The controller waits until connected, with no time limit. While waiting it prints the Wi-Fi status once per second to the console |
| Changed | The tuple (number, status, licence plate) differs from the one drawn last. The first answer always counts as changed |
| Redraw | Only when the data changed. A redraw clears the display and draws all elements again |
| Error | Network error, timeout, or any HTTP status other than 200: the error is printed to the console, the picture stays, the next request follows after 10 seconds |
| Console | The controller prints `wifi status: <code>`, a line when connected, `got: <number> <status> <plate>` and `error: <message>` |

## 4. Parkit side

### 4.1 Request and answer

| Aspect | Value |
|---|---|
| Request | `GET /led_test/{number}`, no header, no key, HTTP, port 3000 |
| Answer | `200` with JSON of three fields |
| Unknown number | `404` (`find_by!` raises `RecordNotFound`). A non-numeric number becomes `0` and gives `404` |

```json
{"panelId":42,"status":"RESERVED","licensePlate":"mTD-1617"}
```

| Field | Value |
|---|---|
| `panelId` | The number of the parking space |
| `status` | `FREE` or `RESERVED` |
| `licensePlate` | Plate of the current reservation, `null` if there is none |

The answer has three fields. The fields of `Json-response.md` are not part of the prototype.

The plate in the example comes from the seed of the local database. In the Parkit interface the vehicle is shown as `mTD-1617 (Buick / A4)`: plate, make and model. Only the plate is in the answer. The display draws the letters in capitals and the `-` as a space: `MTD 1617`.

### 4.2 How the status is determined

1. Find the parking space by `number` (the display of space 42 asks for 42, as decided on 02-11-2026).
2. Take the reservations of this space for today (`active_on_date(today)`). The scope excludes cancelled reservations.
3. A reservation is current if `start_time <= now` and `now < end_time + 1 minute`. The one minute covers reservations that end at 23:59 or 11:59.
4. If there is a current reservation, the status is `RESERVED`, otherwise `FREE`.
5. The plate: for a guest reservation its own `guest_license_plate`, otherwise the plate of the reservation's vehicle (`license_plate_number`).

Time and date use the application time zone (`Time.current`, `Europe/Zurich`).

## 5. Controller side

### 5.1 Display

The picture is 128 x 64 pixels. The driver (`hub75.Hub75(256, 32, panel_type=PANEL_FM6126A)`) sees the display as one strip of 256 x 32 pixels, so `set_pixel` maps the picture: the upper half (y < 32) goes to the pixels 128 to 255, the lower half is turned by 180 degrees and goes to the pixels 0 to 127. Brightness is 1.0.

| Element | Position | Content |
|---|---|---|
| Space number | top left, text scale 2 | white |
| Logo | top right, 16 x 16 pixels | red |
| `BOOKABLE` | centre, scale 2 | green |
| `RESERVED` | top centre, scale 1 | red |
| Licence plate | centre, about 1.5 times the font | white, only when reserved |
| `FULL DAY` | bottom, scale 1 | white. Fixed text (`DURATION = "Full Day"`, drawn in capitals), not taken from Parkit |

The font is 5 x 7 pixels with the letters A to Z, the digits 0 to 9 and the space. Any other character, including `-`, is drawn as a space. A plate longer than 14 characters (spaces count) does not fit the width of the display.

| Server status | Display |
|---|---|
| `FREE` | `BOOKABLE`, green |
| any other | `RESERVED` with the plate, red |

### 5.2 Program parts

The code is in the [controller repository](https://github.com/berufsbildung-basel/parkit-led). In `demo/` each part is a class in its own file 

| Part (`demo/`) | Single file | What it does |
|---|---|---|
| `WifiConnection` (`wifi.py`) | `connect_wifi()` | Switches Wi-Fi on, connects to the hotspot, waits until connected |
| `ParkitClient`, `PanelState` (`parkit_client.py`) | `update_from_server()` | Sends `GET` to the address, raises an error for a status other than 200, reads the JSON and returns the number, the status and the plate. Always closes the connection (`finally`) |
| `ParkingScreen` (`parking_screen.py`) | `show_parking()` | Clears the display and draws the number, the logo, the status, the plate and the duration |
| `Display` (`display.py`), `font.py` | `set_pixel()`, `draw_text()` and others | The matrix: pixels, text, logo. The 128 x 64 to 256 x 32 mapping is here |
| `Controller` (`controller.py`) | main loop | Asks Parkit, compares the result with the last drawn one, redraws if needed, prints errors, waits 10 seconds |
| `main.py` | — | Creates the objects and starts the loop |

## 6. Result and limits

**Result.** The loop ran on the test setup and the display showed data from the local Parkit. Not yet tested: a long run (24 hours), several controllers at the same time, and cancelling or repeating a reservation with the display.

**Limits of the prototype** (what to do about them is planned in [`Productizing the loop`](../controller-software/productizing_loop.md):

| Limit | Effect |
|---|---|
| No authentication, no authorization | Anyone in the network can ask for any space and sees the plate |
| Plain HTTP | Nothing is encrypted |
| Nothing is drawn before the first answer | The display is blank while Wi-Fi connects or Parkit does not answer |
| An error keeps the old picture | After Parkit stops, the display shows old data without a hint |
| `UNAVAILABLE` and archived spaces are not considered | A blocked space is shown as `BOOKABLE` |
| Vehicle type of the space is not considered | A motorcycle space is also answered |
| Wi-Fi without time limit and without watchdog | A controller with a wrong password waits for ever |
| Values typed per board | Wi-Fi name, password and address are written by hand into `config.py` on every board |
| `FULL DAY` is fixed | The display does not show the real duration |
| Answer has three fields | Not the fields of `Json-response.md` |
| No tests | The endpoint has no automatic tests |