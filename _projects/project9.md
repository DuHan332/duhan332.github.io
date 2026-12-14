---
title: "Game Event Tracker (2026)"
year: 2026
collection: projects
permalink: /projects/project9
---

Game Event Tracker is a multilingual web application that collects, organizes, and displays events across multiple games. It brings version updates, server maintenance, seasonal content, limited-time activities, releases, and livestreams into a consistent format.

The project addresses a common challenge: game schedules are scattered across official websites, announcement channels, and community posts, often published in different languages and time zones.

## How It Works

Each game has a dedicated page with an event timeline, ongoing activities, and upcoming schedules. Individual event pages provide descriptions, start and end times, region and version details, and links to original announcements.

The homepage ranks games by the number of confirmed events overlapping a fixed window covering the previous week and the following two weeks.

<figure>
  <img src="{{ '/images/game-event-tracker-2.webp' | relative_url }}" alt="Game Event Tracker homepage" loading="lazy">
</figure>

<figure>
  <img src="{{ '/images/game-event-tracker-1.webp' | relative_url }}" alt="Game directory" loading="lazy">
</figure>

<figure>
  <img src="{{ '/images/game-event-tracker-3.webp' | relative_url }}" alt="Game timeline and next-event countdown" loading="lazy">
</figure>

<figure>
  <img src="{{ '/images/game-event-tracker-4.webp' | relative_url }}" alt="Event list with filters" loading="lazy">
</figure>

## Event Collection and Review

The application combines administrator entry, community submissions, and automated monitoring for selected games.

Events use two publication states: **Announced** and **Confirmed**. Administrators can review submissions, create event drafts, edit translations, and confirm events. Public event views display confirmed entries only.

This workflow separates information discovery from publication, allowing uncertain details to be reviewed before they appear publicly.

## Localization and Time Handling

The interface supports English, Simplified Chinese, and Japanese. Event records preserve their original language and can include localized titles and descriptions.

Timestamps are stored in UTC and displayed in the viewer’s selected time zone. The application defaults to the user’s local time zone, remembers their preference, and accounts for daylight saving time.

## Technical Architecture

The project uses a Next.js and React frontend with a TypeScript and Express backend, backed by MySQL.

Its AWS deployment uses Amplify Hosting for the frontend, API Gateway and separate public and private Lambda functions for the backend, Amazon RDS for the database, and Amazon S3 for game cover storage.

## Project Direction

Game Event Tracker is designed to grow into a broader game information platform. Future development can expand automated announcement coverage, improve review tools, and introduce game tags, categories, and richer discovery filters.
