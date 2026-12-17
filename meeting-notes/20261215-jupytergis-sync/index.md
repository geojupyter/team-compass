---
title: "JupyterGIS sync meeting"
description: |
  A weekly gathering of JupyterGIS team to discuss our progress and help each other out.
  Open to all, but this meeting is _short_ and task-focused, so there will not be time
  for introductions. Please join a community meeting!
date: "2026-12-15"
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

# JupyterGIS sync meeting (2026-12-15)

Please add new agenda items under the `New agenda items` heading!

- [Join us on Google Meet](https://meet.google.com/zhk-vygf-gke)
  - [What time is the meeting in my time zone?](https://dateful.com/convert/utc?t=3pm)
- [Previous meetings](https://compass.geojupyter.org/meeting-notes/)


## Attendees

Your name / GitHub ID / affiliation

* Martin
* Greg
* Matt


## Agenda

* Review our [project board](https://github.com/orgs/geojupyter/projects/2)
  * What items should be added?
  * Are there stale items that are no longer urgent?
  * Are there things we can change about the project board to make it more useful? Add
    more information? Remove steps?
* Funding for technical debt / architecture investment?
    * Schema stuff!
    * Monorepo stuff!
    * UI designer?
    * **Actual GIS user use case review**
        * Tasha can help us find this?
    * Documentation for better user/developer mental models
        * What is a layer vs data source? Do we expose data sources in a different way in the UI?
            * Expose data as 1st class, and give them a UI to pick how it visualizes
            * GeoLibre has a nice system for adding layers that is very explicit and user-driven where ours is more abstract and involves guessing
                * Why do we ask for min/max when adding layers
    * Greg: **Biggest problem is data flow! No structure -- whoever opens the PR is doing data flow their own way. No centralized architecture. Lots of side effects. When you make a change to JGIS file we repaint all the layers!**
        * **Centralized state store!!!** Every component managing its own state. Lots of repeated defensive checks, etc. I.e. all state changes go to a centralized state store and that syncs to the ydoc, and we never update state any other way! One correct way. Well-defined docs & LLM guidance to avoid incorrect usage.
* Gaps in MapLibre/deck.gl to make default
    * Really close!!!
    * deck.gl v9 for now, v10 not ready
    * Should we use v10 if it's in beta/rc?
        * Greg: Plan was to switch @ beta
    * featureStore BS: currently using Docker to run postgis / tipg
        * Challenge: the design is very convoluted. We have multiple layers that are doing weird sync stuff between memory / DB. DeckGL editing is not as simple as openlayers
* JupyterGIS load time / bundle size
    * The JLab loading indicator only shows up after downloads, and this can be disconcerting
    * Can we lazy load more stuff?
        * Is GDAL-WASM being lazy loaded?
    * Split package up more? Break renderer adapters to separate packages
