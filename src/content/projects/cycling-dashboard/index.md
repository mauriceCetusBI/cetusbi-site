---
title: Cycling dashboard
titleAccent: dashboard
summary: Using data from my cycling apps into useful insights.
tags: [Power BI, Python, DBT, DuckDB]
role: Design, build
stack: [Power BI, Python, DBT, DuckDB]
status: Live
started: 2026
order: 1
heroImage:
  image: ./hero.png
  alt: A sneak peak of the dashboard
sticker: Every ride, one view.
why: Rides are data. Use it.
steps:
  heading: Ride. Process. Understand.
  items:
    - title: Collect the files
      text: Data is loaded using python that originates from Garmin, Trainerroad, Strava and local CSVs.
      icon: route
    - title: Process with Python
      text: Based on the medallion architecture, data is processed using DBT, Python and Polars.
      icon: code
    - title: Explore in Power BI
      text: Multiple report pages with one dedicated home page help me understand how I'm performing on the bike.
      icon: chart
stackNote: A serious hobby project for which I'm the only user. Hence, it is a lightweight solution that utilizes some of my personal favorite tooling. Python is used to get data from sources. DBT is used to process data using python models that mostly rely on Polars. Data is processed according to the medallion architecture. Power BI visualizes the data.
# VOORBEELD (verwijder na gebruik): meer laten zien kan op 3 plekken.
# 1. Screenshots: voeg bij `screens` PNG's toe naast dit bestand (daarna `npm run media:strip`).
#    Let op: ze komen in een telefoonframe (staand). Dashboard-schermen zijn liggend en worden daar klein.
# screens:
#   - image: ./overview.png
#     alt: Home page with weekly load and form
#     caption: Home
#   - image: ./climbs.png
#     alt: Climb analysis with power per climb
#     caption: Climbs
# 2. Verhaal: de Markdown hieronder staat onder "Why I built it" (kop = `why`). Gebruik alinea's, links.
# 3. Uitgebreid: schrijf een artikel (tag Build) en koppel het met `projects: [cycling-dashboard]`
#    in de front matter van de post. Het verschijnt dan onder "Related writing" en de hero toont "Build log".
# cardImage:          # landing card picture, replaces `art` there (16:10 works best)
#   image: ./card.png
#   alt: Describe the screenshot
# Add when ready (images next to this file, then run `npm run media:strip`):
# heroImage:
#   image: ./hero.png
#   alt: Describe the screenshot
# screens:
#   - image: ./overview.png
#     alt: Describe the screenshot
#     caption: Overview
# link:
#   label: See the dashboard
#   url: https://example.com
draft: true
---

<!-- Voorbeeld van de body (sectie "Why I built it"). Vervang door je eigen tekst. -->

Apps like Strava, Garmin and Trainerroad don't give me a full overview of how I´m doing on the bike. They also don´t provide the ability to do more deep dive analysis to understand the outcome of certain metrics. What does a TSB of 6 means? Can I push harder on the pedals, do I need more rest? That are some of the questions I get from looking at visuals in either of the apps.

Those apps are not designed to be a data-analysis tool for a cycling data nerd. So, it was time to create my own solution which combines sources and is custom to my needs. Now I'm able to see easily whether my training load is to high, I need to improved pacing consistency during workouts and if my heartrate is improving on longer efforts.
