![Canada One](assets/banner.png)

# Canada One · Guides and mini apps

Plan your first weeks in Canada with a checklist for your province, then explore housing, jobs and local services in English or Russian.

**[Try the nine mini apps](https://canaone.ca/demo/?lang=en)** · [Читать по-русски](README_RU.md) · [Visit Canada One](https://canaone.ca/en/)

[![Guides CC BY 4.0](https://img.shields.io/badge/Guides-CC%20BY%204.0-156457)](LICENSE) [![Apps MIT](https://img.shields.io/badge/Apps-MIT-156457)](apps/canada-newcomer/LICENSE) [![Release v1.1](https://img.shields.io/badge/Release-v1.1-0E3B3B)](https://github.com/canaone-ca/canada-one/releases/tag/v1.1)

![Canada One mini apps in the browser](assets/demo.png)

## Quick start

1. Open **New to Canada** in the demo and select your province.
2. Check off a task and watch your progress change. You can try the apps without signing in or installing anything.
3. For current listings and events, visit [Canada One](https://canaone.ca/en/). The demos use sample data.

## Download everything in one file

**[Download the guide (PDF, English)](downloads/Canada-One-guide.pdf?raw=true)** — opens on a phone or computer; print it or send it to someone who needs it.

[Инструкция на русском (PDF)](downloads/Canada-One-instruktsiya.pdf?raw=true) · All files at once: the green **Code** button at the top of the page → **Download ZIP**. No GitHub account needed.

## Video guide: Toronto road map

[![How to use the Toronto road map — video](images/probki-video-en.png)](https://youtu.be/LsD3dI9nVEg)

Plan a trip, check road closures and cameras before you leave. [Open the map](https://canaone.ca/en/toronto/probki/) · step by step — [Toronto road map](en/15-toronto-road-map.md).

Short version — [Shorts](https://youtube.com/shorts/njPnJ9Bk-Zo) · all video guides — [playlist "How to use Canada One"](https://www.youtube.com/playlist?list=PLCbx2kI2X7A4).

## What do you need to do?

| Task | Guide |
|---|---|
| Get to know the site | [Start in 5 minutes](en/01-start.md) |
| Rent an apartment, room or basement | [Find a place to live](en/02-housing.md) |
| Find work or say you're looking | [Find a job](en/03-jobs.md) |
| Buy something or hire someone | [Buy or find a service](en/04-buy-or-hire.md) |
| Sell, rent out or offer a service | [Post an ad](en/05-post-an-ad.md) |
| Fix or take down your ad | [Edit or remove an ad](en/06-edit-or-remove.md) |
| Keep your money safe | [Protect yourself from scams](en/07-avoid-scams.md) |
| Settle in after moving | [Your first weeks in Canada](en/08-first-weeks.md) |
| Find a doctor, pharmacy or hospital in Toronto | [Doctors and pharmacies](en/09-health.md) |
| Check the subway, elevators or airport | [Getting around](en/10-transport.md) |
| Find out when to leave and check traffic | [Toronto road map](en/15-toronto-road-map.md) |
| Follow news and events | [News, events, weather](en/11-news-events-weather.md) |
| Tell people about your business | [For businesses](en/12-business.md) |
| Jump to a section | [Site map](en/13-site-map.md) |
| Get a quick answer | [Questions and answers](en/14-faq.md) |

## Other open tools

- **[Express Entry CRS calculator](https://github.com/canaone-ca/express-entry-crs-calculator)**: runs in the browser and sends nothing to a server. [Try it](https://canaone.ca/demo/crs/).
- **[cityguide-mcp](https://github.com/canaone-ca/cityguide-mcp)**: for developers and site owners. It lets AI assistants answer from your own city guide, with a link to the page.

## Who it is for

- **People who have just arrived or plan to move.** Documents, health care, housing, work and first steps, in order and in plain language.
- **People who have lived in Canada for years.** Ads, trades, events in Russian and local news.
- **Anyone helping parents, friends or clients.** Download the PDF and go through a section together.
- **Businesses and landlords.** Posting an ad is free.

## What Canada One can do

- **Classifieds:** jobs, housing, cars, items and services. Search in Russian or English; filter by city and price. Filters depend on the category.
- **Free ads** with up to 6 photos. Every ad is reviewed before it goes live.
- **A directory** of Russian-speaking businesses and specialists.
- **City guides** for Toronto, Vancouver, Montreal, Calgary, Edmonton, Ottawa, Winnipeg and Halifax.
- **A guide to Canada:** immigration, taxes, renting, health care, schools, driver's licences, banks.
- **Toronto doctors, pharmacies and hospitals** with phone numbers and a short script for your call.
- **Toronto subway:** stations, line status, elevators and what is nearby.
- **Scam protection:** how to spot a scam and what to do if the money is already gone.
- **News, events in Russian, weather, holidays and consulates.**
- **Just for fun:** horoscopes, tarot and numerology, in Russian.

Not everything is in English yet. Some ads and articles are only in Russian.

## Contact Canada One

| | |
|---|---|
| Website | [canaone.ca/en](https://canaone.ca/en/) |
| Help | [canaone.ca/en/pomosh](https://canaone.ca/en/pomosh/) |
| Phone | +1 416 876-7544 |
| Email | privacy@canaone.ca |
| Social | [Instagram](https://www.instagram.com/canada__one/) · [Facebook](https://www.facebook.com/canaone.ca) · [YouTube](https://www.youtube.com/@canaone_ca) |

> **Watch out for copies.** Never share your password, SMS codes or card details, even with someone who says they are Canada One support. Anyone can copy this repository, so check addresses and phone numbers on [canaone.ca](https://canaone.ca/en/o-proekte/) itself.

## About this repository

It holds guides for people and nine small demo apps. The website's own source code is not here, and we don't take questions through GitHub: please email or call.

The guides were checked against the site on **December 23, 2026**. If a button on the site has a different name, trust the site.

You may copy, print and translate the text under the [CC BY 4.0 licence](LICENSE): credit Canada One and canaone.ca, link to the licence and say if you changed anything. The name, logo and pictures are not included, but you may share and print the whole PDF unchanged: [details](TRADEMARK_EN.md).

## Mini apps

Run the command in a terminal in the app folder. [Download one app and test it offline](apps/README_EN.md).

| Screen | App and local launch command (Python 3) |
| --- | --- |
| [<img src="apps/canada-traffic/docs/screenshots/en-390-now.png" width="64" alt="Current traffic">](apps/canada-traffic/docs/screenshots/en-390-now.png) | **[Traffic](apps/canada-traffic/)**<br>Compare travel times by car and subway.<br>`python3 -m http.server 18744 --bind localhost` |
| [<img src="apps/canada-classifieds/docs/screenshots/en-390-home.png" width="64" alt="Listing search">](apps/canada-classifieds/docs/screenshots/en-390-home.png) | **[Classifieds](apps/canada-classifieds/)**<br>Filter listings by city and price.<br>`python3 -m http.server 18774 --bind localhost` |
| [<img src="apps/canada-news/docs/screenshots/en-390-saved.png" width="64" alt="Saved articles">](apps/canada-news/docs/screenshots/en-390-saved.png) | **[News](apps/canada-news/)**<br>Save articles to read offline.<br>`python3 -m http.server 18754 --bind localhost` |
| [<img src="apps/canada-events/docs/screenshots/en-390-detail.png" width="64" alt="Event details">](apps/canada-events/docs/screenshots/en-390-detail.png) | **[Events](apps/canada-events/)**<br>Pick an event and add it to your calendar.<br>`python3 -m http.server 18784 --bind localhost` |
| [<img src="apps/canada-weather/docs/screenshots/en-390-week.png" width="64" alt="Weekly forecast">](apps/canada-weather/docs/screenshots/en-390-week.png) | **[Weather](apps/canada-weather/)**<br>Check the weekly forecast and plan what to wear.<br>`python3 -m http.server 18734 --bind localhost` |
| [<img src="apps/canada-social/docs/screenshots/en-390-now.png" width="64" alt="Program finder">](apps/canada-social/docs/screenshots/en-390-now.png) | **[Find support](apps/canada-social/)**<br>Find a support program and print a document checklist.<br>`python3 -m http.server 18764 --bind localhost` |
| [<img src="apps/canada-directory/docs/screenshots/en-390-favorites.png" width="64" alt="Saved businesses">](apps/canada-directory/docs/screenshots/en-390-favorites.png) | **[Business directory](apps/canada-directory/)**<br>Find services in your language and save a contact.<br>`python3 -m http.server 18794 --bind localhost` |
| [<img src="apps/canada-newcomer/docs/screenshots/en-390-progress.png" width="64" alt="Checklist progress">](apps/canada-newcomer/docs/screenshots/en-390-progress.png) | **[New to Canada](apps/canada-newcomer/)**<br>Choose your province and check off completed tasks.<br>`python3 -m http.server 18804 --bind localhost` |
| [<img src="apps/canada-health/docs/screenshots/en-390-guide.png" width="64" alt="Care options">](apps/canada-health/docs/screenshots/en-390-guide.png) | **[Health](apps/canada-health/)**<br>Find where to get care and prepare for a phone call.<br>`python3 -m http.server 18814 --bind localhost` |

The apps use demo data. Health and New to Canada also include public reference information from official agencies.

The guides are licensed under [CC BY 4.0](LICENSE). The code in [apps/](apps/) is licensed under MIT. Each app folder includes its own `LICENSE` file.
