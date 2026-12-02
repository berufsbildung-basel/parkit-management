# LED Integration — Prototype Loop: Demo Instruction

**Status:** Implemented as a demo. A step-by-step instruction to run the demo of the [prototype-loop](prototype_loop.md) on a laptop. The steps were run on macOS.

**Summary:** A reservation made in the browser appears on the LED display within about 10 seconds. Everything runs locally: Parkit on a laptop, a phone hotspot, one controller with one display. Nothing is pushed to GitHub or deployed.

> **The demo has no security.** The test endpoint has no key and uses plain HTTP, and the Wi-Fi password is in a local file. Use it only on a laptop with test data.

---

## Contents

1. [Requirements](#1-requirements)
2. [Prepare Parkit](#2-prepare-parkit)
3. [Test data](#3-test-data)
4. [The test endpoint](#4-the-test-endpoint)
5. [Start Parkit and check it](#5-start-parkit-and-check-it)
6. [Controller code](#6-controller-code)
7. [Start the controller and run the scenario](#7-start-the-controller-and-run-the-scenario)
8. [If it does not work](#9-if-it-does-not-work)
9. [After the demo](#10-after-the-demo)

---

## 1. Requirements

- `git`, `mise` (installs the Ruby version of the project) and a running PostgreSQL.
- A phone hotspot on **2.4 GHz** (iPhone: Settings, Personal Hotspot, "Maximise Compatibility"). The Interstate 75 W works only on 2.4 GHz. Keep the hotspot screen open, otherwise the hotspot can switch off.
- The controller with the display, a USB cable, VS Code with the MicroPico plugin.
- The controller file `main.py` with the drawing code (font, logo, `show_parking()`).

## 2. Prepare Parkit

```
git clone https://github.com/berufsbildung-basel/parkit-service.git
cd parkit-service
git switch -c name
mise install
bundle install
export DATABASE_URL=postgresql://localhost/parkit_panels
cp config/application.yml.ci config/application.yml
bin/rails db:create db:schema:load db:seed
```

| Command | What it does |
|---|---|
| `git switch -c name` | Own local branch. Never push it |
| `export DATABASE_URL=...` | Selects a new separate local database. Repeat it in every terminal window that uses Rails |
| `cp config/application.yml.ci ...` | Settings (the real file is ignored by Git). Without it some tests and jobs fail |
| `db:create db:schema:load db:seed` | Creates the database, the tables and the test data of section 3 |

## 3. Test data

The local database is filled by the seed (`db/seeds.rb`): 192 test users (password `test`), a vehicle for each of them (every 18th is a motorcycle) and parking spaces 1 to 8. These numbers are not the real ones. The real spaces have the numbers 42 and 45 to 51 in the real application.

For the demo a local script (`tmp/demo_setup.rb`, not part of the repository) replaces the test spaces by spaces with the real numbers and makes one user, who owns a car, an admin. It creates only the numbers. All other properties of the spaces are default and are not copied from the real ones.

Create `tmp/demo_setup.rb` (the folder `tmp` is ignored by Git):

```ruby
REAL_SPOTS = [42, 45, 46, 47, 48, 49, 50, 51].freeze

seed_spots = ParkingSpot.where.not(number: REAL_SPOTS)
Reservation.where(parking_spot_id: seed_spots.select(:id)).destroy_all
seed_spots.destroy_all
REAL_SPOTS.each { |n| ParkingSpot.find_or_create_by!(number: n) }

user = Vehicle.where(vehicle_type: :car).first.user
user.update_columns(email: 'demo@a.com', role: User.roles[:admin])

puts "Spots: #{ParkingSpot.order(:number).pluck(:number).inspect}"
puts "Demo user: #{user.email} (password: test)"
```

Run `bin/rails runner tmp/demo_setup.rb`. Expected: `Spots: [42, 45, 46, 47, 48, 49, 50, 51]`. The script replaces the seed spaces by the real numbers and makes the owner of the first car an admin (login `demo@a.com`, password `test`). The owner of a car is needed because a reservation requires a vehicle of the type of the space, and the first seed user owns a motorcycle.

## 4. The test endpoint

In `config/routes.rb`, right after `Rails.application.routes.draw do`:

```ruby
get '/led_test/:number', to: 'led_test#show'
```

New file `app/controllers/led_test_controller.rb`:

```ruby
# frozen_string_literal: true

# DEMO ONLY: no authentication. Never commit or deploy.
class LedTestController < ActionController::API
  def show
    spot = ParkingSpot.find_by!(number: params[:number].to_i)
    now = Time.current

    reservation = spot.reservations.active_on_date(now.to_date).find do |r|
      r.start_time <= now && now < r.end_time + 1.minute
    end

    render json: {
      panelId: spot.number,
      status: reservation ? 'RESERVED' : 'FREE',
      licensePlate: reservation && (reservation.try(:guest_license_plate).presence ||
                                    reservation.vehicle&.license_plate_number)
    }
  end
end
```

`ActionController::API` is used instead of the application's `ApplicationController`, so there is no Devise login and no session. This is why the address is open (see the prototype loop spec, section 4).

## 5. Start Parkit and check it

Window 1 (keep it open):

```
export DATABASE_URL=postgresql://localhost/parkit_panels
export OBJC_DISABLE_INITIALIZE_FORK_SAFETY=YES
bin/rails server -b 0.0.0.0
```

`-b 0.0.0.0` accepts connections from the network, not only from the laptop. The second variable avoids a known macOS crash with threads.

Window 2:

```
curl http://localhost:3000/led_test/42
ipconfig getifaddr en0
```

Expected answer: `{"panelId":42,"status":"FREE","licensePlate":null}`. The second command prints the laptop address in the hotspot network (for example `172.20.10.2`). It can change when the phone reconnects.

## 6. Controller code

The code is in the controller repository, in two versions with the same behaviour:

- `demo/`: the code split into modules and classes. Upload the folder `demo` to the board (the imports are `from demo.config import ...`).
- `demo-single-file/`: the team's single `main.py`. Upload `main.py` and `config.py` to the board root.

Both read the Wi-Fi name, the password and the address from `config.py`, which is never committed. Create it from `config.example.py` and fill it in:

```python
WIFI_SSID = "<hotspot name>"
WIFI_PASSWORD = "<hotspot password>"
URL = "http://<laptop address>:3000/led_test/42"
```

The run steps for the board (MicroPico) are in the README of the controller repository. There is no key and no `Authorization` header.

Notes:

- The answer of the test endpoint has no `duration`. The code must not read `data["duration"]`: the key does not exist and every request would end in an error. The text at the bottom of the display is the fixed `DURATION`.
- `API_KEY` and an `Authorization` header are not part of the demo. They belong to the real endpoint.
- Keep only one version on the board. The board starts only the `main.py` in its root folder at power-on.

## 7. Start the controller and run the scenario

Connect the board with USB and run the file (MicroPico, "Run current file"). The console shows `wifi status: ...` while connecting, then a line when connected and `got: 42 BOOKABLE`. The display stays blank until the first answer. Then follow the scenario below. To log in: `http://localhost:3000/users/sign_in`, `demo@a.com`, `test`.

**Scenario**

1. Start Parkit on the laptop and the controller. After the first answer the display shows `BOOKABLE` and `42`.
2. In the browser, log in as the admin user and create a full-day reservation for space 42 for today.
3. Within about 10 seconds the display shows `RESERVED` and the plate.
4. Cancel the reservation (not yet run with the display).
5. Create another reservation (not yet run with the display).


## 8. If it does not work

| What you see | Check |
|---|---|
| `curl` gives no answer | The server runs with `-b 0.0.0.0`, no error in window 1 |
| `curl` gives 404 | Space 42 is missing: run the script of 8.3 (with `DATABASE_URL`) |
| Nothing in the controller console | MicroPico is connected, "Run current file" was used, try another cable |
| `wifi status: ...` repeats | Hotspot is 2.4 GHz, name and password are exact (case and spaces), the phone screen is open |
| Blank display, no error | Wi-Fi is not connected yet (watch the console), or the request did not start |
| `connected`, then `error: ...` | The address in `URL` is current, the server runs, macOS allowed incoming connections |
| `error: HTTP 404` | Space 42 is missing, or `URL` has a typo |
| The display stays `BOOKABLE` after a reservation | The reservation is for another day or half day, or the vehicle type does not match |
| "Only future reservations can be cancelled" | The user is not an admin (section 8) |

## 9. After the demo

Stop the server (`Ctrl+C`), switch the hotspot off and change its password if it was shared. To remove the demo code: `git restore config/routes.rb`, delete `app/controllers/led_test_controller.rb` and `tmp/demo_setup.rb`.