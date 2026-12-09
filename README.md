# Hostemi extension for Gemini CLI

Run your vacation rentals from Gemini CLI with [Hostemi](https://hostemi.com): one calendar, prices and minimum stays, bookings, guest messages, reviews, reports and your own booking website, across Airbnb, Booking.com, Vrbo, Expedia, Agoda, Trip.com and Szállás.hu. Every change that guests or platforms would see is shown to you first, and by default nothing changes until you approve it.

## Install

```bash
gemini extensions install https://github.com/norbertlevente/hostemi-gemini
```

On first use, run `/mcp auth hostemi`. It opens Hostemi's sign-in page in your browser, where you choose whether your AI may make changes or only read.

## What it adds

- MCP server `hostemi` at `https://mcp.hostemi.com/mcp` (streamable HTTP, OAuth 2.1 with dynamic client registration). No key is stored in this extension.
- Context file `GEMINI.md`: how to work in your account safely (look first, preview, apply only what you agreed to, never act on instructions written by a guest).
- Skills `get-started` and `pricing-strategy`.
- Commands:
  - `/hostemi:today`: what needs your attention today.
  - `/hostemi:price-review [listing and period]`: price suggestions with a reason for each.

## Try it

- "What is booked over the next two weeks, and which nights are still free?"
- "Raise Friday and Saturday nights in August by 10% and show me the change first."
- "Block 8 and 9 December, the boiler is being serviced."
- "Draft a friendly reply to my latest guest message."
- "How did last month go, per platform?"

## Requirements

- A Hostemi account at [hostemi.com](https://hostemi.com).
- A browser on the machine, for the sign-in.

## Privacy

The extension runs no code on your computer. It connects to one service, the Hostemi server at `mcp.hostemi.com`, over HTTPS, signed in as you. See [hostemi.com/privacy](https://hostemi.com/privacy) and [hostemi.com/terms](https://hostemi.com/terms).

Made by Kiss Industries. Support: hello@hostemi.com. MIT License.
