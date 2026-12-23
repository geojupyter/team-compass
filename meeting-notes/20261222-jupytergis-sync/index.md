---
title: "JupyterGIS sync meeting"
description: |
  A weekly gathering of JupyterGIS team to discuss our progress and help each other out.
  Open to all, but this meeting is _short_ and task-focused, so there will not be time
  for introductions. Please join a community meeting!
date: "2026-12-22"
image: "../images/standup.jpg"
author:
  - name: "The GeoJupyter community"
categories:
  - "JupyterGIS notes"
tags: [jupytergis-notes]
---

> :pray: **Our apologies, there's no time for introductions!**
>
> We're excited for you to join us, but this meeting is _short_ and _task-focused_.
> Please attend community meetings
> ([see GeoJupyter calendar](https://geojupyter.org/calendar))
> to meet the team and add your own agenda items, and/or
> [introduce yourself on  Zulip](https://jupyter.zulipchat.com/#narrow/channel/471314-geojupyter/topic/Welcome)!

# JupyterGIS sync meeting (2026-12-22)

Please add new agenda items under the `New agenda items` heading!

- [Join us on Google Meet](https://meet.google.com/zhk-vygf-gke)
  - [What time is the meeting in my time zone?](https://dateful.com/convert/utc?t=3pm)
- [Previous meetings](https://compass.geojupyter.org/meeting-notes/)


## Attendees

Your name / GitHub ID / affiliation

* Daniel / `@hodczak` / BIDS
* Matt / `@mfisher87` / DSE
* Greg /`@gjmooney` / QuantStack
* Martin Renou /`@martinRenou` / QuantStack

## Action items

- [ ] Issue: Allow a JGIS setting that sets the default renderer
- [ ] Issue: Document how we support major / breaking changes (e.g. migration guide)
- [ ] Issue: Vestigial abstraction -- what is a StacLayer? Uses the preview image from STAC, but we should use the GeoTIFF if it has overviews. (Greg: I want to fully re-do the stac browser; Matt: Let's use [stac-react](https://github.com/developmentseed/stac-react) :D)

## Agenda

* Review our [project board](https://github.com/orgs/geojupyter/projects/2)
  * What items should be added?
  * Are there stale items that are no longer urgent?
  * Are there things we can change about the project board to make it more useful? Add
    more information? Remove steps?
* **European folks will be off until the new year!**
* Deck.gl/maplibre projection stuff
    * Is Deck.gl alone acceptable?
    * What does MapLibre give us that deck.gl doesn't?
        * Basemaps! https://vis.gl/tangram.gl ?
            * What kinda basemaps does tangram support?
                * Confusing that tangram doesn't specify what it means by basemap :x
    * Is this a deck.gl issue?
        * Greg: The MapLibreOverview class lacks the custom view option
        * Greg & Matt will meet tomorrow to open an issue
* CI failing (integration tests)
    * https://github.com/geojupyter/jupytergis/pull/2111
    * **Stop merging failing PRs!!!**
    * The failing test is related to number of errors in the notebook
    * Could be a JupyterLab release that broke some assumptions. We could pin in CI?
        * Matt, Greg: Strong feeling that pinning is gonna create a new sync problem that we'll forget about. Let's just keep fixing the tests as they fail even if it's JLab's fault
            * Martin: Sounds good, no strong feeling
