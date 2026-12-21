---
title: "GeoJupyter community meeting"
description: |
  A monthly gathering of the GeoJupyter community. Open to all!
date: "2026-11-10"
image: "../images/community-meeting.jpg"
author:
  - name: "The GeoJupyter community"
categories:
  - "Meeting notes"
tags: [meeting-notes]
---

# GeoJupyter community meeting (2026-11-10)

Please add new agenda items under the `New agenda items` heading!

- [Join us on Zoom](https://berkeley.zoom.us/j/99659397059?pwd=519zZJlcAa1TCyJWRYyYbaYDfuaXNo.1)
  - [What time is the meeting in my time zone?](https://dateful.com/convert/utc?t=3pm)
- [Previous meetings](https://compass.geojupyter.org/meeting-notes/)
- [GeoJupyter](https://geojupyter.org) handy links:
  - [GitHub org](https://github.com/geojupyter)
  - [Community calendar](https://geojupyter.org/calendar.html)
  - [Zulip chat](https://jupyter.zulipchat.com/#narrow/channel/471314-geojupyter)


## Attendees

Your name / GitHub ID / affiliation

* Matt / `@mfisher87` / DSE
* Greg / `@gjmooney` / QuantStack


## Agenda & notes

- Prettier/eslint
    - Out of date AF -- prettier config is pretty broken
        - pnpm is calling out deprecated packages, confronting us daily with how old our stack is :)
    - New tooling -- biome / oxc
        - https://oxc.rs/docs/guide/usage/formatter.html
- FOSS4G
    - deck.gl
    - STAC aggregations (https://github.com/stac-api-extensions/aggregation)
- deck gl PR
    - https://github.com/geojupyter/jupytergis/pull/1973
    - Wait for v10? Support for projections, more "magic" to help us do lonboard-style geodataframe viz.
    - integrate with maplibre -- when doing "add layer" you can choose to add a deckgl layer
        - Move towards a more transparent solution -- the user doesn't need to know about the renderer when adding layers!
            - Matt & Greg agree. We think Martin agrees too but we should chat!
        - 3d layers? Are they vector layers? (yes)
            - Call height "elevation"? Is it unitless? Should we match projection units? If unitless, should we use a more generic term like "extrusion length"
- Reworking out schemas
    - Decouple renderers
    - Decouple symbology
    - Find a way to reuse schema 
    - Get rid of RJSF?
- 
- /