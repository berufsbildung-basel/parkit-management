# LED Integration — Security

**Status:** Proposal for review.

**Summary:** API keys, TLS, secure updates, emergency deactivation and stolen devices. For each item this spec says what we need, what already exists in Parkit, what is still missing and how we check it. The prototype has none of these measures: its test endpoint has no key and uses plain HTTP, and runs only on a laptop. Questions for the reviewer are in section 8.

---

## Contents

1. [Goal](#1-goal)
2. [Starting point](#2-starting-point)
3. [Overview](#3-overview)
4. [API keys](#4-api-keys)
5. [TLS](#5-tls)
6. [Secure updates](#6-secure-updates)
7. [Emergency deactivation and stolen devices](#7-emergency-deactivation-and-stolen-devices)


---

## 1. Goal

A controller can read only the data of its own parking space. Its connection is protected. A lost or stolen controller can be cut off quickly. Software on a controller comes only from us.

## 2. Starting point

**Prototype:** no key, no authorization, plain HTTP. Wi-Fi name and password are in a local file on each board.

**Parkit today** (`TBD`):

- API keys for service users exist. Header `Authorization: Bearer <key>`. A key belongs to a service user (role `service`), has rights (scopes), an expiry date and can be revoked.
- Only a hash of the key is stored. The key itself is shown once, when it is created.
- A key that is unknown, revoked or expired gets `401`, even if a session cookie is present.
- The last use of a key (time and address) is recorded, at most once per five minutes.
- Rights of a key are listed explicitly. What is not listed is denied, and a test fails if a key gets a right that is not on the list.
- HTTPS is turned on for the application in production by the authorization hardening PR of the team.

## 3. Overview

| Item | What we need | Exists | Missing |
|---|---|---|---|
| API keys | One key per controller, only its own space | Keys, expiry, revoke, hashed storage | A right for reading a panel and the link of a key to one parking space |
| TLS | Every request over HTTPS, certificate checked | HTTPS in production  | Proof that the controller can check a certificate |
| Secure updates | Only our code runs on the boards | — | A way to update and to check the code |
| Emergency deactivation | A controller can be switched off at once | Revoke a key, disable the service user | The procedure and the display behaviour |
| Stolen devices | A thief gets as little as possible | Revoke a key | The procedure and the Wi-Fi password change |

## 4. API keys

Requirements:

- One key per controller. A key reads only the panel endpoint and only its own space.
- A key can be created, revoked and replaced without code changes.
- The key is never stored in the repository, never logged and never sent in the address.

Plan: use the existing key mechanism. Add the right `panels:read` and the link of a key to one space (see the endpoint spec).

Criteria:

| Test | Passes when |
|---|---|
| Valid key, own space | `200` |
| Valid key, another space | `403` |
| No key, wrong key, revoked key, expired key | `401` |
| Key without the panel right | `403` |
| Search of the repository and of the logs for keys | None found |

## 5. TLS

Requirements:

- Every request of a controller goes over HTTPS.
- The controller checks the certificate and the host name.

What is known: Parkit in production uses HTTPS. What is not known: whether the MicroPython firmware on the board can check a server certificate and which library is used. This is tested before the controller is changed.

Criteria: the controller connects to the `https://` address; it refuses a server with a wrong certificate; it works after a power-off and on (time is needed for the certificate dates).

## 6. Secure updates

Requirements: only code from our repository runs on the boards. A board can go back to the previous working version.

Proposal:

1. First version: the team updates the boards over USB with the tool of the provisioning spec. No remote access to a board.
2. Later: the boards are on a router that gives them internet, so an update without a visit is possible. MicroPython has no built-in SSH server (`TBD`). Options to evaluate: the board fetches updates itself over HTTPS (signed, verified before use), or WebREPL (file copy over Wi-Fi; not confirmed for the Pico W port). A router with mobile internet usually does not accept connections from outside, so the board asking the server is the likelier way. Not tested; which option works on the Pico W is open (question 6).

Criteria: after an update the code version on the board equals the version in the repository (`verify`).

## 7. Emergency deactivation and stolen devices

### 7.1 Emergency deactivation

An administrator can switch off a controller in Parkit in two ways:

- Revoke its key (Administration > API keys).
- Disable its service user. A key of a disabled user does not authenticate.

The effect starts with the next request of the controller. A controller that is switched off or offline cannot be stopped immediately.

On the controller (proposal): after `401` or `403` it shows `NO DATA` and waits a long time before the next request.

Criteria: revoke a key while the controller polls. The next request gets `401` and the display shows `NO DATA`.

### 7.2 Stolen or lost controller

Assume that whoever holds the board can read its files, so the key and the Wi-Fi password on it are known.

Steps:

1. Revoke the key of this controller.
2. Change the Wi-Fi password if all boards share it. Update the other boards with the tool.
3. Set up a replacement with a new key.

The other controllers keep working during these steps.

Criteria: after step 1 the stolen key gets `401`. The other controllers still show correct data.

### 7.3 Monitoring

- Failed authentications and revoked-key requests are logged without the key.
- The last-use time of a key shows which controller is silent.