# Nearby messaging

Yap's messages travel between nearby phones, with no internet needed.

## One switch

There is one switch, **nearby messaging**. Yap decides whether to use Bluetooth or Wi-Fi (including Wi-Fi with no router, on phones that support it). It needs Android 10 or newer.

## Messages hop between phones

If your friend is out of range, your message can be handed to another Yap phone nearby, which carries it and hands it on, like a note passed along a crowded room. The phones carrying it can't read it: it is sealed, and they only know it needs passing on. Carried messages expire.

```mermaid
flowchart LR
    A["Your phone"] -->|sealed message| B["A phone passing by"]
    B -->|sealed message| C["Your friend's phone"]
```

## Nothing sent to strangers is permanent or trackable

- Your phone uses a random label with nearby phones. It changes every time nearby messaging starts and every 10 to 20 minutes after that.
- Messages between friends carry an address that only the two of you can work out, and it changes every hour. Phones carrying them can't tell that two messages are going to the same person.
- Your real identity key is only given to people you add as friends in person.

This makes tracking harder, but it doesn't make you invisible. Someone scanning nearby can still see that a phone is running Yap.

## In the background

Nearby messaging keeps working when Yap is closed or the phone is locked. A "Nearby messaging is on" notification stays in the notification shade while it runs. Tap **Pause** there to turn it off.

Some phone makers stop background apps to save battery. If messages only arrive with Yap open, allow Yap to run in the background in your phone's battery settings.

## What about the internet?

When a friend isn't nearby, Yap also sends your message over the internet, with nothing to set up. It leaves the sealed message on three free public relays, always through Tor (built into Yap), so the relays never see your internet address and can't open the message. Your friend's Yap collects it when it's online. It's one switch, **Messages over the internet**, in Network & connections, on by default. Photos don't go over the internet yet, and while Yap is closed it checks about every 15 minutes.

## What's been tested

The owner has tried nearby messaging on several of their own phones, including a message passed through a middle phone, with the app open and in the background. Radio range, which phone models work and battery use haven't been measured yet.

The technical design is in [local mesh v2](https://github.com/MidnightWoulfe000-lab/-yap-messenger/blob/main/docs/proposals/local-mesh-v2.md).
