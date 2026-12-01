# Dustrunner 2 — Suspension Lab

A self-contained browser-based vehicle suspension testbed. Open `index.html` through a static web host (for example, Cloudflare Pages). No build step or package installation is required; the Three.js module is loaded from jsDelivr, so the page needs an internet connection.

## Controls

- **W** — throttle
- **S** — brake, then reverse at low speed
- **A / D** — steering
- **Space** — rear handbrake
- **R** — reset vehicle
- **Mouse drag** — orbit the chase camera
- **Mouse wheel** — camera distance

## Suspension model

- **Front:** two independent spring-damper corners with separate unsprung wheel masses and tire-contact forces. Each front wheel compresses and rebounds independently.
- **Rear:** one solid axle beam with a shared heave coordinate and a roll degree of freedom. A bump under one rear tire moves and tilts the whole axle, coupling the response at the opposite wheel.
- **Vehicle:** a six-degree-of-freedom sprung chassis with gravity, force-at-contact-point torque, tire grip limits, braking, and underside impact protection.

## Test course

1. **Washboard:** offset bumps and whoops to show front-wheel independence and rear-axle coupling.
2. **7 m take-off ramp:** a long ramp and gap for suspension extension and landing impacts.
3. **Landing mound and run-out:** a raised landing transition followed by a second uneven section.

The live panel shows front-left/front-right compression and the left/right rear spring readings. This is a prototype physics testbed, not a finished racing game.
