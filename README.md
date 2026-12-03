# Multimeter·Live

**Your ZOYI ZT703s, live in the browser.** Watch readings as they happen, see trends and
noise at a glance, log a week of data, and sort parts pass/fail by ear. No install, no
account, no backend. Your data never leaves your machine.

[![Build](https://img.shields.io/github/actions/workflow/status/Fyfar/multimeter-live/deploy.yml?branch=main&label=build)](https://github.com/Fyfar/multimeter-live/actions/workflows/deploy.yml)
[![Version](https://img.shields.io/github/package-json/v/Fyfar/multimeter-live?label=version&color=3b82f6)](https://github.com/Fyfar/multimeter-live/blob/main/package.json)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e)](./LICENSE)
![Stack: Next.js · React · TypeScript · Tailwind · Chart.js](https://img.shields.io/badge/stack-Next.js%2016%20·%20React%2019%20·%20TypeScript%20·%20Tailwind%20v4-3b82f6)

![Multimeter·Live dashboard with the live digital readout, trend chart, and session statistics](./images/dashboard.png)

### **[Open the app →](https://fyfar.github.io/multimeter-live/)**

## Features

- **Live readout and trend chart**, from a 10-second window to the whole session.
- **Histogram** binned to the meter's own resolution: noise, drift and how tightly a batch
  of parts clusters, at a glance.
- **Log for up to 7 days** with running average, min, max, peak-to-peak and standard
  deviation. Searchable log with notes, **CSV export**.
- **Pass/Fail sorting.** Set a reference and tolerance, touch parts one after another, and
  hear the verdict: pass and fail tones are distinct enough to sort a tray of resistors
  without looking at the screen. Verdicts export to their own CSV.
- **Survives a reload, a crash or a browser restart.** The session, its notes and Pass/Fail
  verdicts are saved in your browser every few seconds while you record; when you come back,
  one click restores it. A week-long log comes back in under a second.
- **History of your sessions.** Clearing the log or turning the dial no longer throws a
  session away: it goes to History, where you can restore it, export it to CSV or delete it.
  Sessions are kept for 30 days; short tests (under 30 samples, no verdict or note) are not.
- **Smart capture.** Record only stable values, or let a trigger threshold start and stop
  recording for you.
- **USB or Bluetooth.** Use a USB-UART adapter, or go wireless with a BLE serial module
  wired to the meter. Your USB adapter reconnects on its own when you come back.
- **Desktop, tablet and phone.** The layout adapts to the screen.
- **Installable and offline.** Install it like a native app; after the first visit it
  needs no network. Updates never interrupt a recording.
- **Keyboard shortcuts.** `Space` starts or stops logging, `1`–`5` switch views, `H` flips the
  chart between line and histogram, `?` lists them.
- **Light and dark themes.**

## What you need

**Meter:** a **ZOYI ZT703s** (tested on firmware 1.6.27). The ZT703s+ and ZT706 likely
speak the same protocol but are untested. For Bluetooth, a BLE serial module set to
**115200 baud**: tested with a **JDY-23**; HM-10 and its clones will probably work.

**Browser:**

| | USB | Bluetooth |
|---|:---:|:---:|
| Chrome, Edge, Opera (desktop) | ✓ | ✓ |
| Firefox 151+ (desktop) | ✓ | – |
| Chrome and other Chromium browsers on Android | – | ✓ (untested) |
| Safari, and any browser on iPhone or iPad | – | – |

On iPhone and iPad the app opens but cannot connect: Apple makes every iOS browser use
Safari's engine, which supports neither Web Serial nor Web Bluetooth. The page must be
served over `https://` or `localhost`; the hosted app already is.

## Good to know

- **A saved session is never reopened by itself.** A reload brings back the connection and
  an empty session, with a banner offering Restore, Later or Discard (Discard only hides it;
  it stays in History). A crash, a mode change or a trigger loses at most the last few
  seconds (up to about 20 s if the tab was in the background); Clear saves everything first.
- **Saving is per browser, one tab at a time.** A second tab saves nothing until the first
  one closes, and the header says so. A private window forgets the session when it closes,
  and clearing site data deletes it. The saved copy is a safety net, not an archive: export
  a CSV for anything you need to keep.
- **AC vs DC and frequency are not sent by the meter** over its serial output, so readings
  show as plain "Voltage" and "Current". Check AC/DC on the meter itself.
- **Pass/Fail covers resistance, diode and capacitance.** A dead short reads as "no part",
  so it catches out-of-tolerance parts, not shorts.
- **On a phone, a locked screen or background tab will likely drop Bluetooth.** Great for
  quick checks, not for week-long logging.

> **Not an official ZOYI / ZOTEK product.** Multimeter·Live is an independent,
> community-built project and is **not affiliated with, endorsed by, or supported by ZOYI
> or ZOTEK**. "ZOYI", "ZOTEK", and "ZT703s" are referenced only to describe the hardware
> this tool works with.

## Run it locally

```sh
npm install
npm run dev
```

Then open [http://localhost:3000](http://localhost:3000).

## Contributing

Issues and pull requests are welcome, especially if you can confirm whether a ZT703s+,
ZT706 or an Android phone works. Open an [issue](https://github.com/Fyfar/multimeter-live/issues)
or send a PR.

## Support

Multimeter·Live is free and will stay free. I build it in my spare time, on my own meter. If it
saved you some time at the bench, or you just want to say thanks, you can chip in. It's entirely
optional and unlocks nothing.

Ko-fi doesn't work in my country, so these are the options that do:

| Method | How |
|---|---|
| PayPal | Send to `github@fyfar.uk` |
| Card, Apple Pay, Google Pay | [Monobank jar](https://send.monobank.ua/jar/3AkjJ2Sdzm). Any Visa or Mastercard from any bank works. The jar is in Ukrainian hryvnia and your bank converts it: 200 UAH is about $5, 400 UAH about $10, 600 UAH about $15 |
| USDT | `TJRxeLnhz9HVtbNYGnABvd7nodz2A7381f` on the TRON network (TRC-20 only; other networks will lose the funds) |

If none of these work for you, that's fine. Money isn't the only way to help:

- Tell me what broke. A bug report with your meter model and browser is worth more than a coffee.
- Try it on a meter I haven't tested.
- Tell other owners of these meters that it exists.
- Send a small pull request: a typo, a doc fix, anything.

Thanks for using it either way.

## License

[MIT](./LICENSE)
