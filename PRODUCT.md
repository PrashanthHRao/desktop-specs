# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

delegated: static HTML/CSS/JS — single self-contained `desktop-specs-comparison.html`

## Users

Primary: the owner of the 5-machine fleet, reviewing specs and prices before purchasing upgrade components. Personal reference only.

## Product Purpose

Enable confident buying decisions for upgrading 5 desktop machines (1× Lenovo ThinkCentre M720 Tower, 3× Dell OptiPlex 5060 SFF, 1× HP ProDesk 295 G6 Microtower) by comparing specs side-by-side, showing component swapability, and listing verified part prices with buy links in EUR (Ireland) and INR (India).

## Positioning

Every spec and price is traced to an official manufacturer source or live retailer — no assumptions, no fabricated data. The page exists to be auditable.

## Operating Context

Used during procurement: user opens the page, toggles EUR/INR, reads official source links to verify, then buys parts. Revisited during installation for spec reference.

## Capabilities and Constraints

- Single HTML file — no build step, no frameworks, no external CSS/JS
- Currency toggle: EUR / INR
- All specs sourced from official Lenovo PSREF, HP Support, Dell Support
- All prices from Amazon.ie, Amazon.de, MicroAid.ie, Item.ie, Saturn.de, Coininger, Limerick Computers, Amazon.in

## Evidence on Hand

- `desktop-specs-comparison.html` — 778-line implementation with 3 machine cards, comparison table, compatibility guide, parts/prices (EUR/INR), cost breakdown, official sources section
- Official source PDFs verified: Lenovo M720 Tower PSREF, Dell OptiPlex 5060 SFF Setup & Specs guide

## Product Principles

1. **Verifiable over convenient** — every fact links to its source
2. **Decision-focused** — organized to answer "what do I buy and how much"
3. **No assumptions** — only official specs and live retailer prices
4. **Clean & professional** — the data should be easy to scan and trust
