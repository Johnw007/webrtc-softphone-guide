# WebRTC Softphone Guide: How Browser-Based Calling Actually Works

> A practical guide for developers and product teams building, evaluating, or integrating WebRTC-based softphones for business communication.

This guide covers what WebRTC actually is, how it differs from traditional SIP softphones, what to consider when picking a signaling library, and the things that tend to break in real deployments. Most of the content here came out of debugging real [WebRTC softphone](https://tragofone.com/features/webrtc-softphone/) projects, not from reading the spec.

If something here is wrong or could be better, open an issue or send a pull request. Real-world contributions are welcome.

---

## What WebRTC Actually Is

WebRTC stands for Web Real-Time Communication. It's a set of browser APIs and underlying protocols that let browsers (and apps) handle real-time audio, video, and data without plugins.

The important thing to understand up front is that WebRTC is not a complete protocol stack the way SIP is. It handles media (audio, video, data channels) and the network plumbing around getting that media to flow between two endpoints. It does not handle signaling — meaning there's no built-in way to tell another browser "hey, I want to call you." That part is left up to the developer.

This is the single biggest source of confusion for people coming from a SIP background. SIP gives you signaling and media protocols together. WebRTC gives you media only and expects you to bring your own signaling layer.

## WebRTC vs SIP Softphones

Both let you make calls over IP networks. They solve different problems.

| | WebRTC Softphone | SIP Softphone |
|---|---|---|
| **Runs in** | Browser (or app using WebRTC APIs) | Native app |
| **Signaling** | Custom (you choose: SIP-over-WebSocket, XMPP, proprietary) | SIP (standardized) |
| **Media stack** | Built into the browser, encrypted by default | Implemented by the softphone, varies in quality |
| **Interop with PSTN/PBX** | Needs a gateway | Native |
| **Installation** | Zero (just open a URL) | App install required |
| **Best for** | Click-to-call, embedded calling, agent consoles | Carrier-grade telecom, hardware compatibility |

A WebRTC softphone is fast to deploy, frictionless for end users, and great for embedded use cases. A SIP softphone integrates better with traditional telecom infrastructure and runs at scale on mobile devices more reliably.

The two are not mutually exclusive. Plenty of modern softphones support both, with WebRTC for the browser experience and SIP for native mobile apps.

## Signaling: The Part WebRTC Doesn't Solve for You

Before any media flows, two endpoints have to negotiate the call. They have to agree on:

- That a call is happening at all
- The codecs both sides support
- The ICE candidates (network paths) each side has available
- Who's calling whom and how to route the connection

WebRTC defines the format of this negotiation (SDP — Session Description Protocol), but not how it gets transported. You need a signaling channel of your own.

Common signaling choices:

- **SIP over WebSocket (RFC 7118)** — the most common pick for business softphones. Lets you reuse existing SIP infrastructure (PBX, SBC, registrar) with a WebRTC client.
- **Custom JSON over WebSocket** — common in proprietary systems. Easier to implement from scratch, harder to interoperate with anything else.
- **XMPP / Matrix** — popular in messaging-heavy applications.
- **MQTT or other pub/sub** — rare, but used in some IoT-adjacent calling apps.

For most business softphone use cases, SIP over WebSocket is the right default. It gives you compatibility with the rest of the VoIP world.

## Picking a Signaling Library

If you're building a WebRTC softphone using SIP signaling, you'll likely use one of three libraries.

**JsSIP**
Mature, widely used, supports SIP over WebSocket out of the box. Good documentation. The default choice for most new projects.

**SIP.js**
Also mature, also widely used. Slightly different API design philosophy from JsSIP. Both libraries are solid — pick whichever one's docs you find more readable.

**Custom WebSocket + your own SIP parser**
Don't do this unless you have a very specific reason. You will end up reimplementing things JsSIP and SIP.js already handle correctly, and you'll find new edge cases for years.

For non-SIP signaling, you'll typically be writing the signaling logic yourself, with WebRTC handling only the media layer.

## Media Handling and Codecs

WebRTC mandates support for at least Opus (audio) and VP8 (video). Most browsers also support H.264 and AV1 for video, and PCMU/PCMA for legacy audio compatibility.

Things worth knowing:

- **Opus is the right default for audio.** It adapts to network conditions better than older codecs and gives you HD voice quality on a stable connection.
- **The browser handles encryption automatically.** All WebRTC media is encrypted with DTLS-SRTP by default. You don't have to configure this. You also can't disable it (which is the right design).
- **Codec negotiation happens in SDP.** If you're proxying SDP through your signaling layer, don't accidentally strip codecs you intended to support.
- **Echo cancellation and noise suppression are built in.** Modern browsers do solid AEC and NS automatically. You generally don't need to add anything on top.

## ICE, STUN, TURN

This is where most "why isn't audio working" debugging happens.

**ICE** (Interactive Connectivity Establishment) is the framework WebRTC uses to figure out how two endpoints can actually reach each other across NATs and firewalls.

**STUN** servers help endpoints discover their public IP and port. Most NAT setups can be traversed with STUN alone.

**TURN** servers relay media when STUN isn't enough — typically when one or both endpoints are behind symmetric NAT or restrictive firewalls.

For a production WebRTC softphone, you need both:

- A STUN server (Google's public ones work fine for testing: `stun:stun.l.google.com:19302`)
- A TURN server you control (don't rely on free public TURN servers — they're rate-limited, unreliable, and a privacy concern)

Common TURN server choices: **coturn** (open source, the de facto standard), or commercial managed TURN services if you don't want to operate your own.

If you skip TURN, your softphone will fail in roughly 10-20% of real-world network conditions. Probably not what you want.

## Browser Quirks That Will Bite You

Every browser implements WebRTC slightly differently. The differences are smaller than they used to be, but still real.

**Chrome / Edge**
The most consistent and well-documented WebRTC implementation. Most libraries target Chrome behavior first.

**Firefox**
Mostly compatible with Chrome, but some SDP differences. Test specifically against Firefox before shipping.

**Safari**
The historical pain point. Safari's WebRTC implementation has improved significantly but still has occasional surprises. Notable issues include autoplay policies (audio elements need user interaction), more aggressive permission prompts, and some codec differences. Always test on Safari before claiming cross-browser support.

**Mobile browsers**
WebRTC works on Chrome and Safari on mobile, but with restrictions around background processing. A WebRTC call running in a background tab will often get throttled or paused.

## Mobile WebRTC

WebRTC works on mobile, but with limitations that make it a poor choice for primary mobile calling apps.

The main issue is that mobile operating systems (iOS in particular) aggressively suspend browser tabs in the background. Incoming calls won't ring if the browser tab isn't focused. Battery drain is also significantly worse than a native softphone with proper push notifications.

For mobile, the typical pattern is:

- **Native app for primary mobile calling** (uses WebRTC under the hood, but as a native iOS/Android implementation, not in a browser)
- **Browser-based WebRTC** for desktop and as a fallback

This is part of why most production-grade business softphones ship as native apps for mobile, not browser-only experiences.

## When to Use WebRTC vs SIP

WebRTC is the right call when:

- You need browser-based calling without app installation
- The use case is click-to-call from a website or web app
- You're building an agent console, support widget, or embedded calling experience
- You want fastest possible time-to-deployment
- The audience is desktop-first

SIP softphones are the right call when:

- You need carrier-grade reliability for primary business communication
- The deployment is mobile-first
- Hardware compatibility matters (desk phones, IP phones, headsets with specific integrations)
- Existing telecom infrastructure (PBX, SBC, SIP trunks) needs to be the source of truth
- You need PSTN interop without a gateway in the middle

In practice, many production deployments use both. Browser WebRTC for web access, SIP for native mobile and desktop apps. White-label softphone solutions like [Tragofone](https://tragofone.com/) and Acrobits typically support both stacks for exactly this reason.

## Common Production Pitfalls

Things that go wrong more often than they should:

**Forgetting TURN**
Calls work in the office, fail in 15% of customer environments. Almost always TURN.

**Hardcoded SDP transformations**
If your signaling layer rewrites SDP, you'll eventually break codec negotiation in subtle ways.

**Ignoring browser tab lifecycle**
Background tabs get throttled. Background WebRTC calls stop working. Plan for it.

**Not handling network changes**
Switching between Wi-Fi and cellular mid-call requires ICE restart. Many implementations skip this and just drop the call.

**Skipping browser-specific testing**
Things that work in Chrome don't always work in Safari. Test all three major browsers before shipping.

**Underestimating media server costs**
TURN bandwidth costs add up fast at scale. Budget for it.

**Logging too little**
WebRTC stats (`getStats()`) give you everything you need to debug call quality. Capture them. You'll need them.



## Further Reading

- [WebRTC.org](https://webrtc.org/) — official site, decent intro material
- [RFC 8825](https://datatracker.ietf.org/doc/html/rfc8825) — WebRTC overview
- [RFC 7118](https://datatracker.ietf.org/doc/html/rfc7118) — SIP over WebSocket
- [getStats() documentation](https://www.w3.org/TR/webrtc-stats/) — useful for debugging call quality
- [High Performance Browser Networking](https://hpbn.co/) — Ilya Grigorik's book has a great WebRTC chapter


## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this work.
