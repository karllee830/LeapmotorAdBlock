# LeapmotorAdBlock

A [Surge](https://nssurge.com) module that removes ads from the Leapmotor (零跑) iOS app and stops push registration that is unrelated to the vehicle. Written against app version 1.22.73.

## What it does

| Item | Handling |
| --- | --- |
| Splash screen | Empty response |
| Launch popup, activity popup, service tab popup | Empty response |
| Floating window | Empty response |
| Home carousel | Empty response |
| Mall cards in the feeds | Removed; posts and owner guides are kept |
| Community and marketing push | Registration is answered locally and never reaches the server |

Vehicle hosts are neither decrypted nor modified.

## Requirements

- Surge iOS 5.14.0+ or Surge Mac 5.9.0+
- MITM enabled with a trusted CA certificate, and Rewrite enabled
- A module that blocks HTTPDNS, such as [HTTPDNS拦截器](https://github.com/QingRex/LoonKissSurge). The app resolves its hosts through Alibaba Cloud and Volcengine HTTPDNS, and connections to resolved IP addresses can bypass this module.

## Usage

1. Install `LeapmotorAdBlock.sgmodule` in Surge and enable it.
2. Force-quit the app and open it again. Content cached earlier may show once more.

## Push notifications

Surge cannot filter individual APNs notifications. The module blocks the request that registers the device with the community server instead.

- A registration that is already stored on the server stays valid. If marketing notifications continue, reinstall the app with the module enabled.
- Other notifications sent by the same server, such as community, order and service messages, stop too.
- Vehicle notifications are registered separately by the vehicle SDK, and that request is left alone.
- Instant messages use a different channel and are not affected.

To keep these notifications, set the module argument `block_push` to `#`.

## Troubleshooting

If something is missing or broken, disable the module and restart the app. If an ad remains, look in the Surge request log for the request that returned it.
