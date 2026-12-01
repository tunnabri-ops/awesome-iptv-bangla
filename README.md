# Awesome IPTV Bangla — Curated Bangla IPTV Resource Guide

**Checked playlists, players, EPG tools and a starter playlist for Bangla IPTV — in one place.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

Big IPTV resource lists contain hundreds of links, but none of them is a guide for Bangladesh specifically. This repo is only Bangla/Bangladeshi resources — playlists, players and EPG — with every link in the guide checked with curl on 2026-11-25 (HTTP 200, real `#EXTM3U` content where a playlist is claimed). Anything that could not be verified is left out rather than listed unverified.

## 📁 What's inside

| File | What it is |
|---|---|
| `awesome-bangla.md` | The full resource guide (in Bangla): iptv-org playlists for Bangladesh (`countries/bd.m3u`), Bangla language (`languages/ben.m3u`), world news and sports, the iptv-org repos (iptv, epg, database, awesome-iptv), an EPG warning, and verified players (VLC, mpv). |
| `bangla-starter.m3u` | Small starter playlist: 4 Bangladeshi channels whose stream URLs were re-verified live on 2026-11-25 (HTTP 200 + real `#EXTM3U` content) — Bangla Vision, Boishakhi TV, Ekushey TV, NTV. |
| `README.md` | This file. |

## 🚀 How to use

```bash
# Open the starter playlist in VLC
vlc bangla-starter.m3u

# Or in mpv
mpv bangla-starter.m3u

# Full Bangladeshi playlist (iptv-org, verified #EXTM3U)
mpv https://iptv-org.github.io/iptv/countries/bd.m3u
```

For the detailed guide, read `awesome-bangla.md`. For the full 11-channel Bangladeshi playlist instead of just the 4-channel starter, use [iptv-bangladesh](https://github.com/tunnabri-ops/iptv-bangladesh).

## ⚠️ What was fixed / left out — honest limits

- The old EPG link (`https://iptv-org.github.io/epg.xml`) is now **dead (HTTP 404)** — checked 2026-11-25. iptv-org no longer publishes a single `epg.xml`; grab EPG yourself with the tools in the iptv-org/epg repo. That dead link is deliberately not in the guide.
- T Sports is excluded — its URL returns HTTP 404 (dead since 2026-11-23).
- Kodi was not listed: it did not respond to curl from the checking machine (HTTP 000) in this round, so it could not be verified. Kodi itself is a valid player, it just was not verified here.
- Only the 4 channels re-verified live on 2026-11-25 are in `bangla-starter.m3u`. The other channels from the iptv-org Bangladesh list were not re-verified live that day, so they are left out rather than listed unverified.
- Streams belong to their broadcasters — a channel can change address or go offline at any time.

## 🇧🇩 বাংলা

**Awesome IPTV Bangla — বাংলাদেশি IPTV রিসোর্স গাইড।**

বাংলা IPTV-র জন্য যাচাই করা প্লেলিস্ট, প্লেয়ার, EPG আর টুলস — এক জায়গায়।

- `awesome-bangla.md` — বাংলা IPTV রিসোর্স গাইড: প্লেলিস্ট, প্লেয়ার, EPG, টুলস। প্রতিটি লিংক ২০২৬-১১-২৫ তারিখে curl দিয়ে যাচাই করা (HTTP 200, প্লেলিস্টে `#EXTM3U` আছে)।
- `bangla-starter.m3u` — ছোট স্টার্টার প্লেলিস্ট: ৪টি বাংলাদেশি চ্যানেল, যাদের স্ট্রিম URL আজ আবার যাচাই করা হয়েছে (HTTP 200 + আসল `#EXTM3U` কনটেন্ট)।
- পুরনো EPG লিংক এখন **মৃত (HTTP 404)** — ২০২৬-১১-২৫ যাচাই করা। তাই গাইডে ওই লিংক দেওয়া হয়নি; EPG-র জন্য নিজে grab করার টুল ব্যবহার করুন।
- T Sports বাদ দেওয়া হয়েছে — এর URL HTTP 404 দেয় (২০২৬-১১-২৩ থেকে মৃত)।

## 🔗 Related repos

Part of a small cluster of Bangla IPTV repos. The flagship/main playlist is **iptv-bangladesh** — use it as the main Bangladeshi list; this repo is the curated guide and starter collection around it.

- [iptv-bangladesh](https://github.com/tunnabri-ops/iptv-bangladesh) — **flagship / main playlist:** 11 free-to-air Bangladeshi channels in `playlist_bangladesh.m3u8`, plus a single-channel browser player.
- [iptv-world-bangla](https://github.com/tunnabri-ops/iptv-world-bangla) — 10 live-checked world news channels in `playlist_world.m3u8`, with a browser player that lists the channels to click and play.
- [iptv-database-bangla](https://github.com/tunnabri-ops/iptv-database-bangla) — channel data only: 25 Bangladeshi channels in `channels-bangla.csv`, with a validator (`check-bangla.py`) and a JSON exporter (`export-json.py`). No stream URLs.
- [iptv-player-bangla](https://github.com/tunnabri-ops/iptv-player-bangla) — lightweight static web player: paste any single `.m3u8` link (for example, one from `bangla-starter.m3u`) and press Play.

> **Consolidation note:** use [iptv-bangladesh](https://github.com/tunnabri-ops/iptv-bangladesh) as the main playlist; the others in this cluster are mirrors/collections and tools around it.
