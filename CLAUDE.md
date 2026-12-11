# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Structure

Single-file personal adblock filter list in Adblock Plus 2.0 format. All filters live in `filters.txt`.

## Filter File Format

`filters.txt` uses the Adblock Plus filter syntax with these filter types:

- **Element hiding rules**: `domain##selector` or `domain##selector1 , selector2` (comma-separated selectors on one line)
- **Domain blocking rules**: `||domain^` (blocks all requests to a domain)
- **Pseudo-elements**: `:has()`, `:not()`, `:nth-child()` for conditional/structural matching
- **Extended selectors**: `:matches-attr()` for attribute regex matching (used as a whitespace-tolerant fallback)

Header block (lines 1-7): `[Adblock Plus 2.0]`, title, description, last modified date, expires, homepage, version.

## Filter Organization

Filters are grouped by site with a comment header (`! Site Name`). Current sites:

- Social Media Girls Forum
- Bunkr
- Ashemaletube.com
- ForexFactory
- Deepbrid
- F95zone

Tracking/analytics domain blocks are in their own section without a site grouping.

## Filter Syntax Notes

- Comments start with `!`
- Multi-selector lines use ` , ` (space-comma-space) separator
- `:has(a[rel="sponsored"])` and similar pseudo-selectors match dynamically injected ads
- For randomized class/id selectors (e.g., injected banners), match on shape/structure using attribute selectors like `[style*="position: fixed"]` and `:has()` chains
- Whitespace-tolerant variants are added as commented-out alternatives when inline styles may serialize differently

## Workflow

When adding filters:
1. Add them under the appropriate site comment section (or create a new one)
2. Use the site's domain as the prefix
3. Group related rules together
4. For complex/injected content, add explanatory comments above the rule
5. Commit with a message like: `Update filters.txt to block <description> on <site>`

## Consumption

The list is imported into uBlock Origin or Adblock Plus via the raw GitHub URL. No build step, linter, or tests — it's a plain text file.