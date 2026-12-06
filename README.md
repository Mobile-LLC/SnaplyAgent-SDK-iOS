# Snaply Agent — iOS SDK

Consent-first screen capture for support teams. A support agent requests a screenshot — or a
live view — from the Snaply console; your user sees a native consent card and decides. **No
capture path bypasses the user's approval** — the SDK only captures after an allow is recorded
server-side.

Distributed as a compiled `SnaplyAgent.xcframework` (device + simulator slices,
library-evolution enabled). Requires **iOS 15+**. Zero third-party dependencies.

## Install

In Xcode: **File → Add Package Dependencies…** and enter:

```
https://github.com/Mobile-LLC/SnaplyAgent-SDK-iOS
```

Or in `Package.swift`:

```swift
.package(url: "https://github.com/Mobile-LLC/SnaplyAgent-SDK-iOS", from: "2.60.0")
```

## Usage

```swift
import SnaplyAgent   // the module is SnaplyAgent; the API entry point is the Snaply type

// At app start. environment defaults to .live; see "Environments" below.
// A completion-handler overload exists for call sites without Swift concurrency.
try await Snaply.configure(key: "snap_live_…")

// Optional — attach your signed-in user (otherwise the device is anonymous). Also available
// as the `user:` parameter on configure. phone is optional and E.164 — it lets the
// screen-pop API resolve an incoming caller-ID to this user.
Snaply.identify(id: "u_123", name: "Maya Kowalski", phone: "+14155550142")
// Identifying a different user ends an open screenshot approval — support asks again. A running live share goes on.

// Every device has a permanent support code the caller can read to the support agent:
let code = Snaply.supportCode()

// …or let the SDK present it in the designed popup (works for identified users too):
Snaply.showSupportCode()

// Detach the user (e.g. on logout). The device keeps its support code:
Snaply.reset()

// Events:
Snaply.on(SnaplyCallbacks(
    onAllowed: { capture in print("uploaded:", capture.captureId) },
    onDenied: { print("user declined") },
    onExpired: { print("request expired (60s)") },
    // Live view started or ended.
    onLiveView: { active in print(active ? "live view started" : "live view ended") }
))

// Is support watching or driving the app right now? For anything your app would rather not show or do meanwhile
// (read it from any thread):
if Snaply.isLiveViewActive || Snaply.isRemoteControlActive {
    // hold it back
}

// Tear everything down (also ends an in-flight live session):
Snaply.stop()
```

## Environments

`environment:` selects which Snaply server to talk to:

| `SnaplyEnvironment` | |
| --- | --- |
| `.live` (default) | production — a standard integration never sets `environment:` |
| `.custom(url, serverKeys:)` | a self-hosted server; `serverKeys` are that server's master keys (public halves, base64url) |

```swift
#if DEBUG
try await Snaply.configure(
    key: "…",
    environment: .custom(URL(string: "https://your-host")!, serverKeys: ["<your server's master public key>"])
)
#else
try await Snaply.configure(key: "…")   // .live
#endif
```

**The sealed channel (from 2.52.0).** Everything the SDK and its server exchange — requests, answers, the
socket — is sealed to a key the server publishes and a master key vouches for: a second layer of encryption
inside HTTPS, with no unsealed fallback and nothing to configure. The live server's master keys are built into
the SDK. A `.custom` server is given its own with its address and is not reached without them; for a Snaply
stack on your own machine pass `SnaplyEnvironment.developmentMaster` (a published key, a secret on no machine —
never use it with a remote address).

Each environment has its own products and keys — use the key from the matching environment's
console. (Within one environment, a product also has Test vs Live keys — `snap_test_…` /
`snap_live_…` — where test captures are excluded from quota/billing; that's a separate axis.)

## Redaction

Mark any view and it is covered by a **REDACTED box** in every screenshot and live-view frame —
painted into the image on the device **before it uploads**, so the support agent never sees the
content. It is not a blur applied on the server: no version of the frame contains the real pixels.

Secure text fields (`isSecureTextEntry`) are redacted automatically. **Nothing else is** — mark
whatever you want hidden. What counts as sensitive is your call, not the SDK's, and the same rule
holds on all three SDKs, so one marking pass covers every platform.

```swift
// SwiftUI
TextField("Card number", text: $card).snaplyRedact()
Text(address).snaplyRedact(label: "HIDDEN")

// UIKit
cardField.snaplyRedact()
cardField.isSnaplyRedacted = true
```

You can also set a view's `accessibilityIdentifier` to contain `snaply-redact`, which is useful for
views built in a storyboard.

Restyle every box at once:

```swift
Snaply.setRedactionStyle(SnaplyRedaction(color: .darkGray, label: ""))   // label: "" = plain box
```

A runnable example is in [SnaplyAgent-Example-iOS](https://github.com/Mobile-LLC/SnaplyAgent-Example-iOS).

## Consent model

**Screenshots** (ask-every-time / per-session products):

1. The agent requests a capture; the SDK receives it on the realtime channel.
2. A native consent card appears. The user allows or declines; requests expire after 60 seconds.
3. Only after the allow is recorded does the SDK snapshot **this app's own window** — never
   other apps or the home screen — and upload the PNG.
4. In per-session mode, an allow opens an approval window during which the backend may push
   captures without re-prompting — the approval was recorded when the window opened.

**Live view** (live-view products) is prompt-first too:

1. The agent starts live view → the user sees the *"Share your screen live?"* sheet, whose body
   discloses up front that support may save a snapshot or record the session. **Nothing streams
   before the user taps "Start sharing."**
2. While live, the SDK streams the app's own window at up to 3 frames/second and shows an unmissable
   red indicator: a pulsing red frame around the screen plus a pill —
   *"● Sharing your screen · live"* with a one-tap **Stop**. The indicator never appears in the
   streamed frames.
3. If the agent saves a frame or records the session, the user sees a transient on-device toast
   (*"A snapshot of your screen was saved"* / *"Support is recording your screen"*). Recording
   length is capped (workspace-configurable).
4. Stop (user), End (agent), or expiry tears the stream down. Every consent event — including
   each saved frame and recording — lands in the workspace's immutable consent log.

## Messages (from 2.58.0)

People write to your support team from inside your app and read the answers there. Messages are part of
the workspace's plan and are switched on per product in the dashboard.

```swift
// From your own "Contact us" button:
Snaply.openMessages()

// For a badge on that button — called on the main thread once when the count is known, then at each change:
Snaply.onMessagesUnread = { count in badge.isHidden = count == 0 }
Snaply.messagesUnread   // the same number, from any thread; 0 until the server has answered

// Your colour for the screen — the person's own messages, Send and the unread dot. Your app's tint
// colour without it. The text on it is white, or dark where white could not be read.
Snaply.messages.tintColor = UIColor(red: 0.12, green: 0.44, blue: 0.92, alpha: 1)
```

`openMessages()` opens the SDK's own screen over your app: the person's conversations, one conversation,
and a new message — text only in this version. It follows your app's light or dark appearance and the
SDK's language. It waits for `configure`, and for an `identify` or `reset` called just before it, so it is
safe on the very next line. It never throws: a failure arrives in `onError` — `messages_off` (403) when the
product takes no messages, `no_window` when the app has no visible window, `not_configured` when
`configure` was never called. A reply arrives while the app is open, in the open conversation and in the
count.

Screenshots and live views show the screen as the person sees it, so support sees the conversation too.
Under remote control support taps and types in it as anywhere else in your app, the person watching (2.60.0);
nothing reaches the app under it.

Whose conversations a phone shows: without `identify`, the ones written on this phone. After `identify`,
the ones that user wrote on this phone — the product key ships inside the app, so an id alone does not
open what the same user wrote elsewhere. With a verified identity (`identitySignature`) the user's
conversations from every device. The screen closes when a different user is identified, on `reset()` and
on `stop()`.

An app that never opens Messages, never reads `messagesUnread` and never sets `onMessagesUnread` asks the
server nothing.

### Opening it yourself (2.59.0)

`openMessages()` decides where the screen goes. To put it in your own navigation instead, take it as a view
controller and push it or present it:

```swift
// Pushed: it brings its own top bar and hides yours while it shows; its Back returns to your screen.
navigationController?.pushViewController(Snaply.messagesViewController(), animated: true)

// Presented: its Back on the list closes it.
present(Snaply.messagesViewController(), animated: true)

// Your own way out: its Back calls onClose instead of popping or dismissing the screen.
let messages = Snaply.messagesViewController(onClose: { [weak self] in self?.dismiss(animated: true) })
```

It is the same screen with the same top bar: the list, a conversation and a new message. A conversation goes
back to the list by its ‹; your navigation's swipe back, and a sheet's swipe down, close Messages only from the
list. It hides a tab bar under it and gives your navigation bar back as it was when it leaves. It asks the server
nothing until it is on screen; a failure shows on the screen with Try again and reaches `onError`. When a
different user is identified, or on `reset()`, it empties and reads again where it stands; after `stop()` it
shows its failure until `configure` is called again. Screenshots, live views and remote control treat it as
they treat `openMessages()`: support sees it as the person does and, under remote control, taps and types in it.

## Errors

Failures surface as `SnaplyError` with the backend's error code — e.g. `403 origin_mismatch`
(the key doesn't allow this app's bundle identifier), `403 workspace_suspended`,
`429 quota_exceeded`, `410 request_expired`.

Three come from the SDK itself, with status `0`, reported like any failed `configure`: `no_master_key` (no
master key for this server, nothing sent), `key_list_unavailable` (the server's signed key list could not be
fetched or was not accepted, nothing sent) and `answer_unreadable` (the server's answer did not open).

## Vendor ID

`Snaply.configure(key:…, collectVendorId: false)` opts out of sending the IDFV. It is **on by default**, and the declaration obligation is
yours, not ours: either declare the identifier entry in your store listing (Apple: Identifiers → Device ID), or pass
`false`. It is never the identity key — an install-scoped UUID is, and registration behaves
identically when it is null. iOS returns nil before the first unlock after a reboot; treat nil as normal, never as an error to retry.


## Notes

- The device token authenticates everything after registration and is held in memory only —
  the device re-registers on every cold launch; a non-secret `installId` in UserDefaults keeps
  it the same device across launches.
- Heartbeats every 25 s; reconnects with exponential backoff (capped at 30 s).
- This repository ships only the compiled framework. Versions are immutable tags — update by
  bumping the package requirement.
- Remote control of SwiftUI controls relies on a private Apple API resolved at runtime; the docs'
  *SwiftUI remote control* card says what that means for your App Store submission. From 2.49.1 the
  SDK uses it only up to the newest iOS it was measured on, which is iOS 27 in this release. On a
  newer iOS, UIKit controls still answer to remote control and SwiftUI controls may not until you
  update the SDK.

## Develop

There is nothing to build here. This repository ships the compiled `SnaplyAgent.xcframework`
directly, and each released version is a git tag whose committed framework is that version's build
— which is why SwiftPM resolves it with no extra setup and no separate artifact download. The Swift
source lives in a private repository.

To try the SDK rather than read it, [SnaplyAgent-Example-iOS](https://github.com/Mobile-LLC/SnaplyAgent-Example-iOS)
is a complete app you can run.

## Docs

Full documentation: <https://snaplyagent.com/docs>
