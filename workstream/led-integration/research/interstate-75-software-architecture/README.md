# Interstate 75 W – Software Architecture

**Status:** Proposal – not final and not fully tested.

## 1. Context

The PARKIT project will use eight Interstate 75 W controllers
to display the status of eight parking spaces.

All controllers should use the same software, with individual
parking space IDs and credentials.

## 2. Prototype Polling Loop

![Prototype Polling Loop](diagrams/prototype-polling-loop.png)

The prototype uses MicroPython and gets parking space data
from a local Rails server.

The planned behaviour is:

- Connect to Wi-Fi.
- Request parking space data from the local API.
- Compare the new data with the current display data.
- Update the LED matrix only if the data has changed.
- Wait 10 seconds and repeat.

If a request fails, the controller prints an error and keeps
the current image on the display.

The current code still uses a 10-second delay and redraws
the display after every successful request. This needs
to be changed to match the diagram.

## 3. Production Polling Loop

![Production Polling Loop](diagrams/production-polling-loop.png)

For production, the controller will connect to the real
PARKIT service instead of the local Rails server.

The following changes are planned:

- HTTPS instead of HTTP.
- Individual API keys.
- Automatic Wi-Fi reconnection.
- Request timeouts.
- API response validation.
- Stale data detection.
- NO DATA screen.

### Error Handling

| Error | Planned behaviour |
|---|---|
| 401 / 403 | Show a safe screen and report the error |
| 429 | Respect the Retry-After value |
| Request failed | Keep current data while it is still valid |
| Stale data | Show the NO DATA screen |
| No valid data | Show the NO DATA screen |

The maximum data age and retry intervals still need
to be defined. The diagram must be updated to match
the final error handling.

## 4. Provisioning and Maintenance

All eight controllers should use the same software
from the `parkit-led` repository.

### Device Configuration

Each controller should have its own:

- Device ID
- Parking space ID
- API key

Shared settings include the API URL, polling interval
and Wi-Fi configuration.

Credentials must not be committed to Git.

### Provisioning

A Python provisioning script should automate the setup
of all eight controllers.

The proposed setup process is:

1. Connect the controller via USB.
2. Install the required MicroPython firmware.
3. Install the shared PARKIT software.
4. Set the device and parking space IDs.
5. Add API and Wi-Fi credentials.
6. Restart and test the controller.

A tool such as `mpremote` could be used for this.
Compatibility still needs to be tested.

### Maintenance and Updates

- Maintain one shared software source.
- Use versioned software releases.
- Test updates on one controller first.
- Install approved updates on the remaining controllers.
- Keep individual device configurations during updates.
- Allow recovery to a previous working version.

USB updates are proposed for the first version.
Secure remote updates could be added later.

A central device registry should track device IDs,
parking space assignments, software versions and
device status.

## 5. Security

The following security measures are based on the
meeting with Francesco.

### API Keys

Each controller should have an individual API key
and only access its assigned parking space.

### TLS

All production API requests should use HTTPS with
certificate and hostname validation.

TLS support must be tested on the Interstate 75 W.

### Secure Updates

Software updates should be signed and verified
before installation.

The technical solution still needs to be evaluated.

### Emergency Deactivation

An administrator should be able to disable individual
controllers through the PARKIT backend.

The backend must reject further protected API requests.
The controller should show a safe screen when it
detects the deactivation.

Offline controllers cannot be disabled immediately.

### Stolen Devices

If a controller is stolen:

- Disable the device.
- Revoke its API key.
- Change affected shared credentials if needed.
- Configure a replacement with new credentials.

The remaining controllers should continue working.

### Monitoring

API errors, failed authentication and unusual requests
should be monitored.

Sensitive information must not be included in logs.

## 6. Open Questions

- What is the final production API endpoint?
- How will the reservation duration be provided?
- When should data be considered stale?
- What should the NO DATA screen look like?
- Which provisioning tool should we use?
- How should credentials be stored securely?
- How should secure remote updates work?

---

This document is a proposal and is not final yet.
Feedback and suggestions for improvement are welcome.