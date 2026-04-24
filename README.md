# GitHub Profile Explorer

GitHub Profile Explorer is a product-focused GitHub profile analysis experience designed to help hiring teams, founders, freelancers, and technical decision makers read GitHub profiles with more context.

Live demo: [githubexplorer.dev](https://githubexplorer.dev)

## About This Repository

This is a public showcase repository.

It is meant to present the product, its purpose, and its value without exposing the full source code.

The production application and the analysis engine are maintained in a separate private repository.

## Screenshots

### Home

![Home](./media/home.png)

### Profile Analysis

![Profile Analysis](./media/profile-analysis.png)

### Detailed Analysis

![Detailed Analysis](./media/detailed-analysis.png)

### Compare Mode

![Compare Mode](./media/compare-mode.png)

### Mobile View

![Mobile View](./media/mobile-view.png)

## Why This Product Exists

GitHub is one of the strongest public signals for understanding a developer, but raw profile data is often difficult to interpret in a hiring context.

A standard GitHub profile is useful, but it does not naturally answer questions like:

- What kind of engineering direction does this person show?
- Is there evidence of delivery discipline?
- Are there signs of testing, CI, documentation, or maintenance?
- Which interview questions would actually be relevant for this specific candidate?
- How can a recruiter or hiring manager compare two profiles quickly?

GitHub Profile Explorer was created to turn public GitHub data into a clearer, more structured, and more hiring-friendly experience.

## Product Goals

- make GitHub profiles easier to evaluate at a glance
- support both quick screening and deeper profile review
- surface evidence instead of relying on vanity metrics alone
- help generate better interview conversations
- create a shareable profile and comparison workflow
- support both Turkish and English audiences

## What The Product Solves

### 1. Quick profile reading

The product turns a raw GitHub profile into a cleaner summary with:

- profile card
- language overview
- repository explorer
- quick employer-style evaluation
- profile-based badges and role direction signals

### 2. Optional deep analysis

The product includes a second analysis layer that only runs when requested.

This layer focuses on:

- hiring summary
- strong signals
- risks and unknowns
- role fit
- evidence board
- categorized interview questions

### 3. Better interview preparation

Instead of repeating the same generic questions for every candidate, the detailed analysis now groups interview questions into separate buckets such as:

- general hiring questions
- project-based questions
- technical role questions
- team and process questions
- compensation and expectations questions

This makes the output more useful for real interview flows.

### 4. Side-by-side comparison

The compare mode helps users review two GitHub profiles in a single flow, which is especially useful for shortlisting or reviewing candidate alternatives.

## Why It Matters Today

Technical hiring is faster, more global, and more signal-driven than ever.

Teams often need to evaluate developers before a call, before a technical task, or before a deeper process begins. In that situation, GitHub is valuable, but it is rarely structured enough on its own.

This product matters because it helps teams:

- reduce shallow judgments
- read public work with more context
- ask more relevant questions
- make faster first-pass decisions
- create a better bridge between profile review and interview preparation

## Product Highlights

- GitHub username search
- shareable profile routes
- compare mode
- quick evaluation panel
- optional detailed analysis
- categorized interview question generation
- evidence board based on visible repository signals
- rate limit awareness
- token guidance
- theme switch
- Turkish and English support
- responsive layout

## High-Level Technical Overview

The product is built with a lightweight architecture so it can run in traditional hosting environments without a heavy build pipeline.

Frontend:

- HTML
- CSS
- Vanilla JavaScript with ES modules

Backend:

- PHP endpoints
- server-side analysis engine

Data source:

- GitHub REST API

Client-side experience layers:

- localStorage for recent searches, bookmarks, language, theme, and token
- URL routing for shareable profile and compare views
- responsive UI with keyboard-friendly flows

## Demo And Contact

Live demo: [githubexplorer.dev](https://githubexplorer.dev)

## Notice

See [NOTICE.md](./NOTICE.md) for copyright and usage terms for the public showcase materials.
