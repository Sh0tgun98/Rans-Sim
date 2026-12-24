# Taildragger: S-6 and S-7

A flight simulator about the hard part of flying a taildragger: keeping it straight. It runs in a browser, on a phone or a computer, with nothing to install.

The scenery is simple on purpose. The effort went into how the aircraft fly and how they behave on the ground.

## Aircraft

- **RANS S-6 Coyote II:** four Rotax engines and three wings to choose from
- **RANS S-7S Courier:** 100 hp 912 ULS, sprung rod gear
- **Early RANS S-7:** 582, bungee gear, 204 kg empty

Mods include bush tyres, vortex generators and four kinds of tailwheel. Pilot, passenger, fuel and baggage all change the weight and balance.

## What's modelled

- Stalls and spins, prop wash, P-factor, torque and gyroscopic effects
- Ground effect, sideslip, gusts, thermals and wind shadow behind trees
- Tyres and landing gear that flex, bounce, bend and break
- A tailwheel that steers, then breaks out and swivels when pushed too hard

Sizes, weights, balance and control throws come mainly from RANS manuals and drawings. Where there were no figures they are estimated, and the Help tab says where.

## Places to fly

- A home strip, sealed or grass, wet or dry
- A one-way valley strip and a steep topdressing strip
- Turangi Aerodrome (NZTN), built from LiDAR and aerial photos
- A backcountry map with six rough landing sites, including a river bar, a ridge top and a lake beach

Seven lessons cover three-pointers, wheel landings, crosswinds and slips. Every landing gets a score, a replay and advice.

## Controls

| | Keyboard |
|---|---|
| Stick | W A S D or arrow keys (S or down is stick back) |
| Rudder | Q and E |
| Throttle | R and F |
| Brakes | B for both, comma for left, full stop for right |
| Flaps | V down, Shift+V up |
| Trim | T and G |
| Camera | C |

Phones get on-screen controls. Gamepads work when plugged in, and joysticks and pedals can be set up under Settings.

## Running it

Download `index.html` and open it in a browser. It needs an internet connection, because it loads Three.js and a font from the web.

## Licence

No licence is granted for the code. You're welcome to play it, but please ask before reusing or redistributing it.

The Turangi aerial imagery and elevation data built into `index.html` are separate. They stay under CC BY 4.0, credited below. RANS names belong to their owner and are used only to identify the aircraft.

## Credits

Built with Claude and [Three.js](https://threejs.org).

Turangi aerial imagery sourced from the LINZ Data Service and licensed by Waikato Regional Aerial Photography Service (WRAPS) 2021 for reuse under CC BY 4.0. Elevation: LINZ and Waikato Regional Council, CC BY 4.0.

This is a home-made project, not made or endorsed by RANS Designs. It is a game, not for flight training or navigation.
