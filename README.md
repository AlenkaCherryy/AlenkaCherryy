# Hi, I'm a performance marketer who automates the boring half of marketing.

I run paid campaigns and weekly analytics for hotels and restaurants in Moscow (hotel Plaza Garden Moscow WTC, RFR Grill, Satelinn) — and I spend the other half of my time building small tools so this reporting writes itself.

## What I do

- **Paid ads**: weekly performance reporting across a large Yandex Direct portfolio (~30 campaigns, 5 business directions) — budgets, CPA/ROAS, creative rotations, search query mining.
- **Web analytics**: Yandex Metrika (10+ counters), ecommerce attribution, E-commerce bookings/revenue reporting, CallTouch call tracking — plus a healthy dose of bot-traffic forensics.
- **Landing pages**: event and campaign pages for hotels/restaurants on Tilda (built and maintained through the Tilda API).

## Projects

### 🔄 Weekly-Report-Pilot *(current, MVP)*
One command → two finished PowerPoint weekly reports (news + ads) instead of 1–2 hours of manual data wrangling.
- Scrapes the hotel-site news feed, pulls article metrics and ecommerce bookings from the Yandex Metrika API (automatic attribution), pulls last week for deltas.
- Renders the reports with `python-pptx` + `matplotlib` in the exact format the client already gets.
- Baked-in "golden test": output numbers must match the hand-built reference report.
- `Python · requests · Yandex Metrika API · python-pptx · matplotlib`

### 📊 Marketing reporting & attribution
Weekly portfolio reporting that reconciles Direct spend with ecommerce revenue, channel attribution (automatic vs last-sign) and ROAS per direction — the numbers management actually signs off on.
- Found and fixed a systematic attribution error that understated ad revenue by 20–50%.

### 🎄 Campaign landing pages on Tilda
Seasonal event landings (New Year 2027 masquerade series) built and edited programmatically via the Tilda API; ads, UTM tracking and Metrika goals wired end-to-end.
- `Tilda API · Yandex Direct · Metrika goals`

## Stack

- **Python**: `requests`, `python-pptx`, `matplotlib`, small CLI pipelines
- **Ads & analytics**: Yandex Direct API, Yandex Metrika API, Wordstat, CallTouch
- **Web**: Tilda (API-driven), GA/Metrika tags, UTM architecture
- **Automation**: Claude Code for planning, code review and MCP-driven APIs

## Now

Building the weekly-report pipeline end-to-end and shipping it as an open example template.

<!-- Optional contact line once you have one:
📮 open to collaboration on marketing automation and analytics tooling -->
