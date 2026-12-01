# Interstate 75 W – Software Architecture

**Status:** Proposal – not yet finalized.

## Contents

1. [Context](#1-context)
2. [Goals](#2-goals)
3. [Prototype Polling Loop](#3-prototype-polling-loop)
4. [Production Polling Loop](#4-production-polling-loop)
5. [Provisioning and Maintenance](#5-provisioning-and-maintenance)
6. [Security](#6-security)
7. [Implementation Plan](#7-implementation-plan)
8. [Open Questions](#8-open-questions)

## 1. Context

The PARKIT LED integration uses eight Interstate 75 W controllers
to display the current reservation status of eight parking spaces.

Each controller communicates with the PARKIT API, retrieves parking
space data and updates its connected LED matrix when necessary.

This document describes the proposed software architecture, from
the initial local prototype to production deployment, including
device provisioning, maintenance and security.

## 2. Goals

- Display the current parking space status.
- Update the LED matrix only when the displayed data changes.
- Handle network and API failures reliably.
- Maintain a single software source for all eight controllers.
- Minimize device-specific configuration.
- Support secure communication and software updates.
- Allow individual devices to be deactivated.

## 3. Prototype Polling Loop

The prototype communicates with a locally running Rails instance
to retrieve parking space data.

![Prototype Polling Loop](diagrams/prototype-polling-loop.png)

### Behaviour

1. Connect to Wi-Fi.
2. Request parking space data from the local API.
3. Check whether the request was successful.
4. Compare the received data with the currently displayed data.
5. Update the LED matrix only if the data has changed.
6. Wait 10 seconds and repeat.

### Error Handling

If the request fails due to a network issue, timeout or
unsuccessful HTTP response, the controller prints an error
message and keeps the current image on the LED matrix.

The next request is attempted after 10 seconds.

## 4. Production Polling Loop

The production loop extends the prototype with additional error
handling, authentication and data validation.

![Production Polling Loop](diagrams/production-polling-loop.png)

### Required Changes

| Area | Prototype | Production |
|---|---|---|
| API | Local Rails instance | PARKIT production service |
| Communication | Local HTTP | HTTPS with TLS validation |
| Authentication | Local test setup | Individual device API keys |
| Configuration | Test configuration | Device-specific configuration |
| Error handling | Basic request failure handling | HTTP status handling and recovery |
| Data validity | No stale data handling | Stale data detection |
| Display fallback | Keep current image | Defined NO DATA screen |

### HTTP Status Handling

| Status | Proposed behaviour |
|---|---|
| 200 OK | Process parking space data |
| 401 Unauthorized | Handle invalid credentials |
| 403 Forbidden | Handle denied or revoked access |
| 429 Too Many Requests | Respect Retry-After when provided |
| Other errors | Log the error and retry according to the retry policy |

### Stale Data

The controller should track when parking space data was last
successfully retrieved.

If the data becomes outdated, the controller should switch to
a defined NO DATA screen instead of displaying potentially
incorrect reservation information indefinitely.

The exact timeout and fallback behaviour still need to be defined.

## 5. Provisioning and Maintenance

**Status:** Proposed concept. Diagram pending.

All eight Interstate 75 W controllers should use the same
software source from the `parkit-led` repository.

### Shared Software

The following components should be identical across all
controllers:

- API client
- Polling logic
- Display rendering
- Error handling
- Data validation
- Update mechanism

### Device-Specific Configuration

Each controller should receive only the configuration required
for its individual operation:

- Device ID
- Parking space ID
- API credentials
- Wi-Fi credentials, where required

Credentials must not be committed to the Git repository.

### Provisioning Tool

A central provisioning tool should support:

- Initial software installation
- Device-specific configuration
- Credential provisioning
- Software version verification
- Replacement of defective controllers

### Maintenance

Software updates should be managed centrally using versioned
releases.

The update process should verify the authenticity and integrity
of the software before installation and provide a recovery
mechanism if an update fails.

The exact provisioning and update technologies still need
to be evaluated.

## 6. Security

**Status:** Proposed concept. Diagram pending.

The following security requirements are based on the security
topics discussed with Francesco.

| Topic | Proposed implementation |
|---|---|
| API keys | Individual, revocable API keys for each controller |
| TLS | HTTPS communication with certificate validation |
| Secure updates | Authenticated and integrity-verified software updates |
| Emergency deactivation | Server-side device deactivation and safe display fallback |
| Stolen devices | Revoke compromised credentials |
| Logging | Record relevant errors without exposing sensitive information |
| API monitoring | Monitor unusual requests and device activity |
| DDoS protection | Server-side rate limiting and appropriate API protection |

### Emergency Deactivation

An administrator should be able to deactivate individual
controllers through the PARKIT backend.

A deactivated controller must no longer receive protected
parking space data and should switch to a defined safe display
state once it detects the deactivation.

### Stolen Devices

If a controller is stolen, its API credentials must be revoked
without affecting the remaining controllers.

Remote deactivation cannot be guaranteed while a device is
offline. Therefore, server-side credential revocation is essential.

## 7. Implementation Plan

- [x] Create prototype polling loop diagram.
- [x] Create production polling loop diagram.
- [ ] Review and finalize both polling diagrams.
- [ ] Define production API requirements.
- [ ] Create provisioning and maintenance diagram.
- [ ] Define provisioning tooling.
- [ ] Create security architecture diagram.
- [ ] Define secure update mechanism.
- [ ] Test TLS support on the Interstate 75 W.
- [ ] Test network failure and recovery behaviour.
- [ ] Test stale data and emergency deactivation.
- [ ] Validate the architecture on all eight controllers.

## 8. Open Questions

1. What is the final production API endpoint?
2. Should the production polling interval remain at 10 seconds?
3. How long should data remain valid after a failed request?
4. What should the NO DATA screen look like?
5. How should device credentials be generated, stored and rotated?
6. Which provisioning tool should be used?
7. How should secure software updates be distributed and verified?
8. How should emergency deactivation be implemented?
9. How should device status and software versions be monitored?

---

This architecture is a working proposal and is subject to further
discussion, implementation and testing.

Feedback and suggestions for improvement are welcome.