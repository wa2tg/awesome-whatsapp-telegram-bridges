# Awesome WhatsApp to Telegram Bridges

A curated, honest list of ways to send messages between WhatsApp and Telegram, in both directions: mirror a group, auto-forward a channel, or chat 1-to-1 across the two apps. It goes from quick manual tricks to fully managed services, including open-source projects and paid competitors.

> **Disclosure:** maintained by the team behind [wa2tg.app](https://wa2tg.app). We list our own service next to every alternative we know of, with honest pros and cons. Corrections and additions are welcome via pull request.

## Contents

- [Quick comparison](#quick-comparison)
- [Telegram channel → WhatsApp channel](#telegram-channel--whatsapp-channel)
- [Manual methods](#manual-methods-free)
- [Managed services](#managed-services-run-for-you-no-server)
- [No-code automation](#no-code-automation-you-build-the-flow)
- [Official and hosted APIs](#official-and-hosted-apis-build-it-yourself)
- [Open source](#open-source-self-hosted)
- [Unified inbox apps](#unified-inbox-apps)
- [How to choose](#how-to-choose)

## Quick comparison

| Option | Type | Group ↔ group, both ways | Telegram channel → WhatsApp channel | Setup | Your WhatsApp number linked? | Price (Dec 2026) |
|---|---|---|---|---|---|---|
| [wa2tg.app](https://wa2tg.app) | Managed service | Yes, with media and sender names | Yes, one way (also WhatsApp channel → Telegram) | ~2 min on a website, no QR | No, runs on its own number | Free tier; Group $5/mo, Channel $10/mo, Pro $20/mo, Business $50/mo |
| [WHAMetrics Bridge](https://whametrics.com) | Managed service | Check their docs | Yes, they publish a channel-to-channel guide | No-code | Check their docs | See their site |
| Zapier / Make / n8n | Automation platform | You build it | You build it | Hours | Needs a WhatsApp API number | Platform plan + API fees |
| WhatsApp Business API / Twilio | Official API | You write the bridge | You write the bridge | Days to weeks, Meta approval | Business API number | Per-message fees |
| [watgbridge](https://github.com/akshettrj/watgbridge) | Open source, self-hosted | Yes | Not its focus | Server + code | Yes, by QR | Free + hosting |
| [matterbridge](https://github.com/42wim/matterbridge) | Open source, self-hosted | Yes, via connectors | Not its focus | Server + config | Yes | Free + hosting |
| [mautrix](https://github.com/mautrix) bridges | Open source, Matrix | Through a Matrix room | No | Matrix homeserver | Yes | Free + hosting |

## Telegram channel → WhatsApp channel

A common need: you publish on a Telegram channel and want every post to appear on your WhatsApp channel (or a WhatsApp group) automatically, without posting twice.

What to check in any tool:

- **Media**: photos and videos should arrive as real media, not as file attachments.
- **WhatsApp channel limits**: WhatsApp channels only show text, photos and videos. Files, audio, voice notes and polls can't be posted there, so a good tool sends a short note instead (in a WhatsApp group these can arrive normally).
- **Edits and deletions**: does fixing a post on Telegram update the WhatsApp copy?
- **Your number**: self-hosted bots link your personal WhatsApp by QR; managed services usually publish from their own number, added as admin of your channel.
- **Several destinations**: can one Telegram channel feed more than one WhatsApp channel or group?

Guides: [Telegram channel to WhatsApp channel](https://wa2tg.app/telegram-channel-to-whatsapp-channel) (also in [Portuguese](https://wa2tg.app/pt/canal-telegram-para-canal-whatsapp), [Spanish](https://wa2tg.app/es/canal-telegram-a-canal-whatsapp), [French](https://wa2tg.app/fr/canal-telegram-vers-chaine-whatsapp), [Arabic](https://wa2tg.app/ar/qanat-telegram-ila-qanat-whatsapp)) · [Telegram channel to a WhatsApp group](https://wa2tg.app/how-to/auto-forward-telegram-channel-to-whatsapp).

## Manual methods (free)

**Copy / paste and Share.** Fine for one or two messages; free; but it does not scale.

**Export chat.** WhatsApp and Telegram chat exports drop most media and formatting; a one-off dump, not a live sync.

## Managed services (run for you, no server)

**[wa2tg.app](https://wa2tg.app)**: hosted WhatsApp ↔ Telegram bridge. Mirrors a WhatsApp group and a Telegram group both ways (text, photos, videos, voice notes, files, sender names); auto-forwards a Telegram channel into a WhatsApp channel or group, and a WhatsApp channel into Telegram, one way; and wa2tg Talk relays 1-to-1 chats between a WhatsApp user and a Telegram user. No code, no QR, no server; about 2 minutes to set up; runs on its own number, so yours is never linked. Pricing: free tier with daily limits; Talk $3/month; Group $5/month; Channel $10/month; Pro $20/month (3 bridges); Business $50/month (20 bridges). Groups and channels start with 5 days free. Guides: [Telegram to WhatsApp](https://wa2tg.app/send-telegram-messages-to-whatsapp), [WhatsApp to Telegram](https://wa2tg.app/how-to/send-whatsapp-messages-to-telegram), [Telegram channel to WhatsApp channel](https://wa2tg.app/telegram-channel-to-whatsapp-channel), [pricing](https://wa2tg.app/pricing), [is it safe](https://wa2tg.app/security).

**[WHAMetrics Bridge](https://whametrics.com)**: managed, no-code forwarding between WhatsApp and Telegram, with filtering options and a published guide for Telegram channel → WhatsApp channel. Check their site for current pricing and limits.

**[BridgeWire](https://www.bridgewire.cloud/)** is a hosted Telegram and WhatsApp forwarding service. It supports Telegram → WhatsApp Channel forwarding for text, photos and videos, with filtering and delivery logs. It links your own WhatsApp account by QR. WhatsApp forwarding starts at £7.99/month; the free plan is Telegram-only.

## No-code automation (you build the flow)

**Zapier / Make / n8n.** Connect triggers and actions, but you still need a WhatsApp API provider on the WhatsApp side, and you build and maintain the flow. Good for custom logic; hours to set up; per-task pricing.

## Official and hosted APIs (build it yourself)

**WhatsApp Business API (Meta Cloud API).** Official and powerful, but setup, approval and per-message fees; you write the Telegram side.

**Twilio for WhatsApp.** Hosted access to the official API; per-message fees; you write the bridge.

**WHAPI.cloud and Wassenger.** Hosted unofficial WhatsApp APIs; flat per-number fee; you still build the bridge.

## Open source (self-hosted)

Free, but you host and maintain a server and link a WhatsApp session on your own number.

- [watgbridge](https://github.com/akshettrj/watgbridge): WhatsApp ↔ Telegram bridge in Go; a bot plus your own linked WhatsApp session.
- [matterbridge](https://github.com/42wim/matterbridge): bridges many chat platforms, including Telegram and WhatsApp via a connector.
- [mautrix-whatsapp](https://github.com/mautrix/whatsapp) and [mautrix-telegram](https://github.com/mautrix/telegram): Matrix bridges; powerful, but you run a Matrix homeserver.

## Unified inbox apps

Not a bridge between two separate groups; these put several chat apps into one client.

- [Beeper](https://www.beeper.com/): one inbox for many messengers. Great for reading everything in one place, but it does not mirror a Telegram group or channel into WhatsApp.

## How to choose

- **One or two messages:** copy and paste.
- **A group on both apps, both ways, with media, nothing to maintain:** a managed service such as [wa2tg.app](https://wa2tg.app).
- **Every Telegram channel post on your WhatsApp channel, automatically:** a managed channel forwarder (wa2tg.app or WHAMetrics), or your own bot if you're happy to host it and link your number.
- **Custom automation with a developer on hand:** the WhatsApp Business API plus Zapier, Make or n8n.
- **Full control and comfortable running a server:** watgbridge, matterbridge or the mautrix bridges.

---

Not affiliated with Meta, WhatsApp, or Telegram. Prices and features of other projects change; check their sites. Corrections and additions are welcome via pull request.
