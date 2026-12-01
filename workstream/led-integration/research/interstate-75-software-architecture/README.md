# Interstate 75 W – Software Architecture

**Status:** Proposal – not yet finalized.

## Contents

1. [Context](#1-context)
2. [Goals](#2-goals)
3. [Current Software Architecture](#3-current-software-architecture)
4. [Prototype Polling Loop](#4-prototype-polling-loop)
5. [Production Polling Loop](#5-production-polling-loop)
6. [Provisioning and Maintenance](#6-provisioning-and-maintenance)
7. [Security](#7-security)
8. [Implementation Plan](#8-implementation-plan)
9. [Testing and Acceptance Criteria](#9-testing-and-acceptance-criteria)
10. [Open Questions](#10-open-questions)

## 1. Context

The PARKIT LED integration uses eight Interstate 75 W
controllers to display the reservation status of eight
parking spaces.

Each controller retrieves parking space data from the
PARKIT API and renders the corresponding information
on its connected LED matrix.

The current prototype uses MicroPython and communicates
with a locally running Rails instance.

This document describes the current implementation and
the proposed architecture for production deployment,
provisioning, maintenance and security.

## 2. Goals

- Display the current parking space status.
- Display the parking space number and reservation details.
- Update the LED matrix only when necessary.
- Handle network and API failures reliably.
- Prevent outdated reservation information from being
  displayed indefinitely.
- Maintain one shared software source for all eight
  controllers.
- Minimize device-specific configuration.
- Simplify installation, maintenance and replacement.
- Support secure communication and software updates.
- Allow individual controllers to be deactivated.

## 3. Current Software Architecture

The current prototype combines display rendering,
network communication, API requests and polling logic
in a single Python script.

### 3.1 Dependencies

| Module | Purpose |
|---|---|
| `hub75` | Communication with the LED matrix |
| `time` | Polling delays and connection waiting |
| `network` | Wi-Fi connectivity |
| `urequests` | HTTP requests to the PARKIT API |

The controller requires a compatible MicroPython build
that provides the HUB75 driver and networking support.

### 3.2 Software Components

| Component | Current implementation |
|---|---|
| Display initialization | `hub75.Hub75()`, `matrix.start()` |
| Pixel mapping | `set_pixel()` |
| Text rendering | `draw_text()`, `centered_text()`, `smaller_text()` |
| Logo rendering | `draw_logo()` |
| Display layout | `show_parking()` |
| Network connection | `connect_wifi()` |
| API communication | `update_from_server()` |
| Polling | Main `while True` loop |
| Error handling | `try/except` in the polling loop |

### 3.3 Display Configuration

The current display configuration uses four LED panels.

| Parameter | Value |
|---|---|
| Controller | Interstate 75 W |
| Logical width | 128 pixels |
| Logical height | 64 pixels |
| HUB75 chain width | 256 pixels |
| HUB75 chain height | 32 pixels |
| Panel driver | FM6126A |
| Brightness | 1.0 |
| Font | Custom 5 × 7 bitmap font |

The `set_pixel()` function translates logical display
coordinates into the physical HUB75 panel coordinates.

This allows the software to render content on a logical
128 × 64 display while using a 256 × 32 panel chain.

The mapping also accounts for the orientation of the
individual panels.

The physical panel arrangement must be verified against
the final display mounting configuration.

### 3.4 Display Rendering

The `show_parking()` function is responsible for rendering
the parking space information.

The display includes:

- Parking space number
- Adobe logo
- Parking space status
- License plate, when reserved
- Reservation duration, when available

The current implementation supports the following
display states:

| State | Colour | Display content |
|---|---|---|
| BOOKABLE | Green | Parking space number, status, duration |
| RESERVED | Red | Parking space number, status, license plate, duration |

The `NO DATA` state is planned for production but is
not implemented in the current prototype.

The duration is referenced by the display renderer
but is not defined or retrieved from the API in the
provided implementation.

### 3.5 API Communication

The prototype retrieves data from a local Rails endpoint.

Example:

```text
GET http://<rails-host>:3000/led_test/42
```

The API request is handled by `update_from_server()`.

The function:

1. Sends an HTTP GET request.
2. Checks whether the HTTP status is 200.
3. Parses the JSON response.
4. Closes the HTTP response.
5. Updates the local parking space information.

The following fields are accessed by the current code:

| API field | Purpose |
|---|---|
| `panelId` | Displayed parking space identifier |
| `status` | Current parking space status |
| `licensePlate` | License plate of the reservation |

Example response:

```json
{
    "panelId": 42,
    "status": "FREE",
    "licensePlate": null
}
```

This example illustrates the fields accessed by the
current implementation. It is not a finalized API contract.

### 3.6 Status Mapping

The current implementation converts the API status into
a display status.

| API status | Display status |
|---|---|
| FREE | BOOKABLE |
| Any other value | RESERVED |

For production, supported API status values should be
explicitly validated.

Unknown or invalid status values should not automatically
be interpreted as reservations.

### 3.7 Current Limitations

The following limitations have been identified in the
provided prototype code:

- The polling interval is currently 60 seconds.
- The LED matrix is redrawn after every successful request.
- Previous display data is not compared with new data.
- Wi-Fi credentials are hardcoded.
- The API endpoint is hardcoded.
- Wi-Fi connection attempts have no explicit timeout.
- Automatic Wi-Fi reconnection is not implemented.
- HTTP requests have no explicitly configured timeout.
- API authentication is not implemented.
- Communication uses HTTP instead of HTTPS.
- Stale data detection is not implemented.
- The NO DATA screen is not implemented.
- Reservation duration is not initialized.
- API response validation is limited.
- Device-specific configuration is not separated.
- Central software updates are not implemented.

These limitations should be addressed during the
transition from prototype to production.

## 4. Prototype Polling Loop

The prototype communicates with a locally running
Rails instance to retrieve parking space data.

![Prototype Polling Loop](diagrams/prototype-polling-loop.png)

The diagram represents the intended prototype behaviour.
Some parts still need to be implemented in the current code.

### 4.1 Intended Behaviour

1. Initialize the LED matrix.
2. Connect to Wi-Fi.
3. Request parking space data from the local Rails API.
4. Check whether the request was successful.
5. Receive and process the parking space data.
6. Compare the received data with the current display state.
7. Update the LED matrix only if the data has changed.
8. Wait 10 seconds.
9. Repeat the polling loop.

### 4.2 Current Implementation

The current polling loop is:

```python
connect_wifi()

while True:
    try:
        update_from_server()
        show_parking()
    except Exception as e:
        print("error:", e)

    time.sleep(60)
```

The current implementation redraws the display after
every successful API request and waits 60 seconds
before repeating the loop.

### 4.3 Required Prototype Changes

To match the intended prototype behaviour:

- Change the polling delay from 60 to 10 seconds.
- Store the previous successfully displayed state.
- Compare new data with the previous display state.
- Redraw the display only when the data changes.
- Always render the first valid response.
- Initialize or retrieve the reservation duration.
- Ensure that all required display values are valid
  before clearing and redrawing the LED matrix.

### 4.4 Error Handling

If a request fails because of a network issue, timeout
or unsuccessful HTTP response, the controller should:

1. Print the error.
2. Keep the current image on the LED matrix.
3. Wait 10 seconds.
4. Attempt the next request.

The current implementation catches exceptions inside
the polling loop and prints an error.

However, preserving the current image is not guaranteed
if an exception occurs during display rendering after
the matrix has already been cleared.

## 5. Production Polling Loop

The production loop extends the prototype with secure
communication, authentication, data validation and
improved error handling.

![Production Polling Loop](diagrams/production-polling-loop.png)

The diagram is a proposed architecture and does not
represent implemented production functionality.

### 5.1 Required Changes

| Area | Current prototype | Production |
|---|---|---|
| API | Local Rails endpoint | PARKIT production API |
| Communication | HTTP | HTTPS with TLS validation |
| Authentication | None | Individual device API key |
| Configuration | Hardcoded | Separate device configuration |
| Polling | 60 seconds | Proposed 10 seconds |
| Rendering | Every successful request | On display state change |
| Wi-Fi | Initial connection | Connection and reconnection |
| Error handling | Generic exceptions | Status-specific handling |
| Data validation | Limited | Validated API response |
| Data freshness | Not tracked | Stale data detection |
| Fallback | Current image where possible | NO DATA screen |

### 5.2 HTTP Status Handling

| Status | Proposed behaviour |
|---|---|
| 200 OK | Validate and process parking space data |
| 401 Unauthorized | Log authentication failure and show safe fallback |
| 403 Forbidden | Log denied access and show safe fallback |
| 429 Too Many Requests | Respect Retry-After when provided |
| 5xx Server Error | Log error and retry with backoff |
| Other errors | Log error and apply the retry policy |
| Network failure | Attempt reconnection and check data freshness |

The exact retry intervals and authentication failure
behaviour still need to be defined.

### 5.3 Network Management

The production controller should:

- Detect Wi-Fi connection loss.
- Automatically attempt reconnection.
- Use a connection timeout.
- Use an HTTP request timeout.
- Avoid continuous requests during network failures.
- Apply a suitable retry and backoff strategy.
- Resume normal polling after successful reconnection.

The controller must not remain indefinitely blocked
while attempting to establish a connection.

### 5.4 Data Validation

Before updating the display, the controller should
validate the received API response.

Validation should include:

- Required fields are present.
- Field types are correct.
- The parking space assignment is correct.
- The parking space status is supported.
- Reservation information is valid.
- Text values fit the supported display layout.

Invalid responses should not overwrite the last
valid display state.

### 5.5 Stale Data

The controller should track the time of the last
successfully validated API response.

Data freshness must also be checked when requests fail,
not only after successful responses.

If the data exceeds a defined maximum age, the
controller should display the NO DATA screen.

This prevents outdated reservation information from
being displayed indefinitely.

The exact maximum data age still needs to be defined.

### 5.6 Display States

| State | Description |
|---|---|
| BOOKABLE | Valid data indicates a free parking space |
| RESERVED | Valid data indicates a reservation |
| NO DATA | No valid or sufficiently recent data is available |

A deactivated controller should also switch to a
defined safe display state.

The final appearance of the NO DATA screen still
needs to be agreed upon.

### 5.7 Display Update Logic

The controller should maintain the previously rendered
display state.

A display update should occur when:

- The first valid response is received.
- The parking space status changes.
- The license plate changes.
- The reservation duration changes.
- The display switches to NO DATA.
- Valid data becomes available again after NO DATA.

The comparison should include the actual display state,
not only the previous API response.

This ensures that the display is restored correctly
after a temporary error or fallback state.

### 5.8 Proposed Software Structure

The current prototype combines all responsibilities
in a single Python script.

For production, the software should be separated into
small modules with clearly defined responsibilities.

| Module | Responsibility |
|---|---|
| `main.py` | Initialization and polling loop |
| `display.py` | HUB75 initialization and display rendering |
| `assets.py` | Font and logo definitions |
| `wifi.py` | Wi-Fi connection and reconnection |
| `api_client.py` | HTTP requests and authentication |
| `state.py` | Display state comparison and data freshness |
| `config.py` | Loading and validating device configuration |

This structure is a proposal and should be adapted
to the existing repository and hardware limitations.

## 6. Provisioning and Maintenance

All eight Interstate 75 W controllers should use the
same software source from the `parkit-led` repository.

The goal is to avoid maintaining eight separate versions
of the controller software.

### 6.1 Shared Software

The following components should be identical across
all eight controllers:

- HUB75 driver configuration
- Pixel mapping
- Font and logo assets
- Display rendering
- Wi-Fi connection management
- API client
- Polling logic
- Data validation
- Error handling
- Display state management

Changes should be implemented centrally and distributed
as versioned software releases.

### 6.2 Device-Specific Configuration

The current prototype contains hardcoded Wi-Fi
credentials and an API URL.

These values should be separated from the shared
application code.

| Parameter | Configuration scope |
|---|---|
| Device ID | Individual |
| Parking Space ID | Individual |
| API Key | Individual |
| Wi-Fi SSID | Deployment-specific |
| Wi-Fi Password | Deployment-specific |
| API Base URL | Shared |
| Polling Interval | Shared |
| Maximum Data Age | Shared |
| Display Brightness | Shared or individual, if required |

Example non-secret device configuration:

```json
{
    "device_id": "board-01",
    "parking_spot_id": "01"
}
```

Example shared configuration:

```json
{
    "api_base_url": "https://<parkit-service>",
    "poll_interval_seconds": 10
}
```

These values are illustrative and do not represent
the finalized production configuration.

API keys and Wi-Fi passwords must be provisioned
separately and must not be committed to Git.

### 6.3 Provisioning Tool

A Python-based provisioning tool should automate
the initial setup of all eight controllers.

The tool should support:

- Selecting a connected controller.
- Installing the required MicroPython firmware.
- Installing the shared PARKIT software.
- Assigning a device ID.
- Assigning a parking space ID.
- Provisioning API credentials.
- Provisioning Wi-Fi credentials.
- Validating the configuration.
- Verifying the installed software version.
- Performing an initial functional test.

Initial provisioning should preferably be performed
via USB from a provisioning workstation.

Possible tools include:

- `mpremote`
- Custom Python provisioning scripts
- A compatible MicroPython firmware installation process

The compatibility of these tools with the Interstate
75 W and its HUB75-enabled firmware must be verified.

### 6.4 Initial Setup Process

1. Connect the controller to the provisioning workstation.
2. Select the approved software release.
3. Install compatible MicroPython firmware if required.
4. Install the shared PARKIT software.
5. Assign a unique device ID.
6. Assign the parking space ID.
7. Register the device in the PARKIT backend.
8. Provision API and Wi-Fi credentials.
9. Restart the controller.
10. Verify the Wi-Fi connection.
11. Verify API authentication.
12. Verify the parking space assignment.
13. Verify the LED matrix output.
14. Record the installed software version.

A controller should only be considered ready for
deployment after all required checks have passed.

### 6.5 Device Registry

A central device registry is proposed to maintain
an overview of all eight controllers.

The registry should contain:

- Device ID
- Assigned parking space
- Installed software version
- Activation status
- Last successful communication
- Installation date
- Maintenance history

Example device assignments:

| Device | Parking Space |
|---|---|
| Board 01 | Spot 01 |
| Board 02 | Spot 02 |
| Board 03 | Spot 03 |
| Board 04 | Spot 04 |
| Board 05 | Spot 05 |
| Board 06 | Spot 06 |
| Board 07 | Spot 07 |
| Board 08 | Spot 08 |

These identifiers are examples and must be replaced
with the actual PARKIT parking space identifiers.

The device registry must not expose plaintext
credentials.

### 6.6 Software Versioning

The controller software should use versioned releases.

Each release should include:

- A unique software version
- A Git tag
- Release notes
- Required MicroPython firmware version
- Software integrity information
- Configuration requirements

All controllers should normally run the same approved
software version.

### 6.7 Software Updates

The proposed update process is:

1. Implement changes in the shared source code.
2. Review and test the changes.
3. Create a versioned software release.
4. Verify release authenticity and integrity.
5. Install the release on one test controller.
6. Verify API communication and display rendering.
7. Distribute the release to the remaining controllers.
8. Verify the installed software versions.
9. Record the update results.

Updates must preserve device-specific configuration
and credentials.

The initial update mechanism should use the USB
provisioning tool.

Secure remote over-the-air updates may be considered
after their feasibility has been evaluated.

### 6.8 Update Recovery

If an update fails, the controller should be
recoverable using a previously working software
release or the USB provisioning tool.

The recovery process should:

- Restore compatible firmware if required.
- Restore the approved controller software.
- Preserve or securely reprovision configuration.
- Verify API communication.
- Verify display functionality.

Automatic rollback is a possible future improvement
but is not currently implemented.

### 6.9 Maintenance and Monitoring

The following information should be available
for maintenance:

- Device availability
- Installed software version
- Last successful API request
- Network connection failures
- Authentication failures
- Invalid API responses
- Stale parking space data
- Software update failures

The current prototype only prints errors locally.

Central monitoring and device status reporting
must still be designed and implemented.

Logs must not contain API keys, Wi-Fi passwords
or unnecessary personal information.

### 6.10 Device Replacement

If a controller becomes defective or is stolen,
it should be possible to replace it without
modifying the shared software.

The proposed replacement process is:

1. Deactivate the old controller.
2. Revoke its API credentials.
3. Connect the replacement controller.
4. Install the approved software release.
5. Assign a new device ID.
6. Assign the original parking space ID.
7. Generate new API credentials.
8. Provision the replacement controller.
9. Verify its functionality.
10. Activate the replacement controller.

Credentials from the old controller must not be reused.

The remaining seven controllers should not be affected
by the replacement.

### 6.11 Proposed Repository Structure

```text
parkit-led/
├── src/
│   ├── main.py
│   ├── display.py
│   ├── assets.py
│   ├── wifi.py
│   ├── api_client.py
│   ├── state.py
│   └── config.py
├── config/
│   ├── defaults.json
│   └── device.example.json
├── tools/
│   ├── provision.py
│   ├── update.py
│   └── verify.py
├── tests/
├── README.md
└── .gitignore
```

The provisioning tools should run on the provisioning
workstation rather than on the Interstate 75 W itself.

Only the required runtime software and configuration
should be installed on the controller.

This repository structure is a proposal and should
be adapted to the existing implementation.

## 7. Security

The following security requirements are based on the
security topics discussed with Francesco.

The current prototype does not implement the proposed
production security mechanisms.

### 7.1 API Authentication

Each controller should receive an individual API key.

The PARKIT backend should:

- Authenticate each controller.
- Authorize access only to its assigned parking space.
- Support individual credential revocation.
- Support credential rotation.
- Reject invalid or deactivated credentials.

An API key must not provide unrestricted access
to the PARKIT service.

### 7.2 TLS

Production communication must use HTTPS.

The controller should:

- Validate the server certificate.
- Verify the server hostname.
- Reject invalid or untrusted certificates.
- Avoid falling back to insecure HTTP.
- Maintain the time required for certificate validation.

TLS support, certificate validation and time
synchronization must be tested with the selected
MicroPython firmware.

### 7.3 Credential Management

Sensitive credentials include:

- API keys
- Wi-Fi passwords
- Software signing keys

Credentials must not be:

- Hardcoded into the shared source code.
- Committed to Git.
- Included in software releases.
- Exposed through logs.

Software signing keys must remain outside the
controllers.

The secure storage capabilities of the Interstate
75 W must be evaluated.

Physical access to a controller may allow locally
stored credentials to be extracted.

### 7.4 Secure Software Updates

Software updates should be authenticated and
integrity-verified before installation.

The proposed mechanism should include:

- Versioned software releases.
- Digitally signed release artifacts.
- Signature verification before installation.
- Protection against unauthorized updates.
- Recovery after failed updates.

A checksum alone is not sufficient to establish
the authenticity of a software release.

The feasibility of signature verification, secure
boot and remote updates must be evaluated on the
Interstate 75 W.

### 7.5 Emergency Deactivation

An administrator should be able to deactivate
an individual controller through the PARKIT backend.

The proposed process is:

1. Mark the controller as deactivated.
2. Revoke or disable its API credentials.
3. Reject further protected API requests.
4. Switch the controller to a safe display state
   when it detects the deactivation.

An offline controller cannot be guaranteed to
receive an immediate deactivation command.

Therefore, local stale data handling and server-side
credential revocation are essential.

### 7.6 Stolen Devices

If a controller is stolen:

- Deactivate the device in the registry.
- Revoke its API credentials.
- Review potentially exposed credentials.
- Rotate affected shared credentials if necessary.
- Review relevant API activity.
- Provision the replacement with new credentials.

The remaining controllers should continue operating
without requiring new individual API keys unless
their credentials are also affected.

### 7.7 Logging and Monitoring

Relevant events should include:

- Failed authentication attempts
- Repeated request failures
- Unexpected API activity
- Device deactivation
- Software updates
- Credential changes

Sensitive information must not be exposed in logs.

License plates should not be logged unless explicitly
required and approved.

### 7.8 API Protection

The PARKIT backend should implement appropriate
protection against excessive or unauthorized requests.

Possible measures include:

- Rate limiting
- Device-specific authorization
- Request monitoring
- Credential revocation
- DDoS protection at the infrastructure level

Eight controllers polling every 10 seconds would
generate approximately 48 requests per minute during
normal operation.

The final polling interval and API limits should be
agreed upon with the PARKIT backend team.

## 8. Implementation Plan

### Phase 1 – Prototype

- [x] Initialize the HUB75 LED matrix.
- [x] Implement logical pixel mapping.
- [x] Implement font and logo rendering.
- [x] Implement parking space display rendering.
- [x] Implement initial Wi-Fi connection.
- [x] Implement local API requests.
- [x] Implement basic exception handling.
- [x] Create prototype polling loop diagram.
- [ ] Initialize reservation duration.
- [ ] Implement the intended 10-second polling delay.
- [ ] Implement display state comparison.
- [ ] Verify the complete prototype on the hardware.

### Phase 2 – Production

- [x] Create production polling loop diagram.
- [ ] Define the production API contract.
- [ ] Separate configuration from source code.
- [ ] Refactor the software into modules.
- [ ] Implement Wi-Fi reconnection.
- [ ] Implement request timeouts.
- [ ] Implement HTTP status-specific handling.
- [ ] Implement API response validation.
- [ ] Implement stale data detection.
- [ ] Implement the NO DATA screen.

### Phase 3 – Provisioning and Maintenance

- [ ] Create provisioning architecture diagram.
- [ ] Select compatible provisioning tools.
- [ ] Implement the provisioning script.
- [ ] Define the device configuration format.
- [ ] Implement software version reporting.
- [ ] Define the device registry.
- [ ] Define the software release process.
- [ ] Implement software update tooling.
- [ ] Define update recovery procedures.
- [ ] Test provisioning on all eight controllers.

### Phase 4 – Security

- [ ] Create security architecture diagram.
- [ ] Implement individual API keys.
- [ ] Implement parking space authorization.
- [ ] Verify TLS certificate validation.
- [ ] Define credential storage and rotation.
- [ ] Define secure software update verification.
- [ ] Implement emergency deactivation.
- [ ] Define stolen device procedures.
- [ ] Implement appropriate monitoring.

### Phase 5 – Deployment

- [ ] Review the architecture specification.
- [ ] Resolve relevant open questions.
- [ ] Complete hardware integration tests.
- [ ] Verify all eight device configurations.
- [ ] Verify production API communication.
- [ ] Verify failure and recovery behaviour.
- [ ] Obtain required deployment approvals.

Checked implementation items indicate functionality
present in the provided source code, not completed
hardware testing.

## 9. Testing and Acceptance Criteria

| Test | Expected result |
|---|---|
| Initial Wi-Fi connection | Controller connects successfully |
| Wi-Fi connection loss | Controller reconnects automatically |
| Valid API response | Correct parking space information is displayed |
| First valid response | Display is initialized correctly |
| Unchanged API response | Display is not unnecessarily redrawn |
| Changed reservation | Display is updated |
| Invalid API response | Invalid data is rejected |
| Request timeout | Controller remains operational |
| HTTP 401/403 | Protected data is no longer displayed |
| HTTP 429 | Retry policy respects rate limiting |
| Server failure | Controller retries without blocking indefinitely |
| Stale data | NO DATA screen is displayed |
| Connection recovery | Valid parking space information is restored |
| Device configuration | Correct parking space is assigned |
| Invalid TLS certificate | Connection is rejected |
| Device deactivation | Further protected API access is denied |
| Software update | Configuration and credentials are preserved |
| Failed update | Controller can be recovered |
| Device replacement | Other controllers remain operational |
| Eight-device deployment | All devices run the same approved software |

All tests must be performed on the selected hardware
and firmware before production deployment.

## 10. Open Questions

### API and Polling

1. What is the final production API endpoint?
2. What are the supported API status values?
3. How will reservation duration be provided?
4. Does panelId represent the parking space identifier?
5. Should the production polling interval be 10 seconds?
6. What is the maximum acceptable data age?
7. What retry and backoff strategy should be used?

### Display

8. What should the NO DATA screen look like?
9. How should long license plates and unsupported
   characters be handled?
10. Is the current pixel mapping compatible with the
    final physical panel arrangement?
11. Should brightness be configurable?

### Provisioning and Maintenance

12. Which MicroPython firmware version should be used?
13. Which provisioning tools are compatible?
14. Where should device configurations be managed?
15. Where should the device registry be implemented?
16. How should software versions be reported?
17. How should software updates be distributed?
18. Are secure remote updates technically feasible?
19. How should failed updates be recovered?

### Security

20. How should individual API keys be generated?
21. How should credentials be securely stored?
22. How should credentials be rotated?
23. Does the selected firmware support reliable
    TLS certificate and hostname validation?
24. How should the controller synchronize its time?
25. How should software signatures be verified?
26. How should emergency deactivation be implemented?
27. How should stolen devices be handled?
28. What monitoring and API protection are required?

---

This architecture is a working proposal and is subject
to further discussion, implementation and testing.

Feedback and suggestions for improvement are welcome.