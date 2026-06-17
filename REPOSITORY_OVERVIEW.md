# Repository Overview

This repository is a Markdown-first brand and commerce knowledge base for Carbolance. Its main purpose is to act as the single source of truth for product copy, brand rules, campaign ideas, website copy, SEO snippets, asset references, and future channel integrations.

At its current stage, this is not primarily an application. It is a structured content and brand operating system, with a small Python tooling layer that validates content and begins to connect the library to external systems such as Shopify.

## Core Idea

Carbolance Space keeps brand and product knowledge in plain Markdown so humans and AI agents can read, edit, retrieve, and reuse it consistently. The repository is designed around stable, portable content rather than platform-specific storage.

Important principles:

- Markdown files are the canonical source of truth.
- Git provides version history and collaboration.
- Content is organized by domain under `library/`.
- Product and brand copy should stay concise, on-brand, and reusable.
- Validation scripts help keep product structure and links consistent.
- Future integrations can sync selected content into commerce, CMS, ad, email, or asset systems.

## Main Repository Areas

### `library/`

The `library/` directory is the heart of the repository. It contains the actual brand, product, marketing, and website content.

### `library/brand/`

This directory holds the core brand system:

- Brand voice and tone
- Identity and positioning
- Colors
- Typography and fonts
- Brand story and community
- Ethos, culture, strategy, and perspective

The most operational file for copy generation is `library/brand/voice-and-tone.md`, which defines the preferred Carbolance writing style: modern, calm, confident, clear, refined, functional, and easy to read.

### `library/products/`

This directory stores product pages and metadata. Each product is represented by one flat Markdown file.

Product files follow a structured format with sections such as:

- Tagline
- Description
- Features
- Materials & Care
- Fit
- Meta
- SEO

This structure makes product content easy to validate, reuse, and eventually sync into Shopify or other commerce systems.

### `library/collections/`

This directory contains collection-level copy and product groupings. Collections can reference products by slug or by Markdown links to the product files.

### `library/website/`

This directory contains website-specific content and guidance, including landing page copy, about page copy, product page guidelines, product page copy, and website to-do notes.

### `library/campaigns/`

This directory stores campaign and marketing strategy material, including overall marketing direction, apparel marketing, and promotional offer guidance.

### `library/creatives/`

This directory captures creative direction, including graphics ideas and video editing guidance. It is intended to support ads, social content, reels, stories, influencer concepts, and UGC planning as the library grows.

### `library/copywriting/`

This directory contains reusable copy blocks and lifecycle messaging, including welcome emails, thank-you copy, and post-delivery survey email content.

### `library/seo/`

This directory stores reusable SEO snippets, tags, titles, meta descriptions, and future schema-related guidance.

### `library/assets/`

This directory defines how brand and media assets should be organized. It includes guidance for brand assets, photography notes, and an image metadata sidecar template.

The conventions describe a future-facing asset structure for:

- Source files
- Exported derivatives
- Brand files
- Templates
- Channel-specific media outputs
- Metadata sidecars for image generation, licensing, and usage notes

## Tooling

The `scripts/` directory contains lightweight automation and validation tools.

### `scripts/validate_products.py`

Validates product Markdown files by checking:

- Kebab-case filenames
- Required product sections
- Preferred section ordering
- Required Meta and SEO fields

The recommended strict validation command is:

```bash
python3 scripts/validate_products.py --strict
```

### `scripts/linkcheck.py`

Checks Markdown links under `library/` and verifies that relative links point to existing files.

This supports the repository convention that internal references should be plain relative Markdown links.

### `scripts/import_metafields.py`

Imports selected sections from product Markdown files into Shopify product metafields.

It maps Markdown sections such as Tagline, Description, Features, Materials & Care, Fit, and SEO fields into Shopify metafield namespaces and keys.

### `scripts/export_metafields.py`

Exports Shopify product metafields to JSON for inspection or backup.

### `scripts/generate_tree.py`

Generates the detailed ASCII tree in `tree_structure.md`.

### `scripts/setup_git_hooks.sh`

Installs local Git hooks from `.githooks/`.

## Top-Level Documentation

The root of the repository contains several orientation files:

- `README.md` gives a quick purpose, structure, and validation overview.
- `VISION.md` describes the future direction of the Space as a content and context system.
- `AGENTS.md` defines how autonomous or assistive agents should work in the repo.
- `CONTRIBUTING.md` explains simple content contribution expectations.
- `CHANGELOG.md` records meaningful changes.
- `tree_structure.md` provides a generated snapshot of the repo structure.
- `carbolance-brand-meaning.md` contains a deeper brand meaning document.

## Agent-First Design

This repo is intentionally designed for agent-assisted work.

`AGENTS.md` instructs agents to treat Space Markdown as canonical unless a human explicitly overrides it. Agents are expected to stitch context together from existing files before generating new content, preserve traceability, follow library conventions, validate links, and surface uncertainty instead of guessing.

The intended agent archetypes include:

- Context Scout
- Copy Crafter
- Asset Librarian
- Activation Pilot

Together, these point toward a future system where AI agents can retrieve brand context, draft copy, prepare assets, validate structure, and eventually prepare deployment payloads for external systems.

## Current State

The repository currently functions as a structured content library with early automation.

It already supports:

- Product copy storage in Markdown
- Brand voice and identity guidance
- Website and marketing copy organization
- SEO snippet storage
- Asset naming and metadata conventions
- Product structure validation
- Link validation
- Early Shopify metafield import/export workflows

It does not yet appear to contain a full application, front-end editor, CMS, or complete integration layer. Those are described as future development directions in `VISION.md`.

## Future Direction

The stated vision is for this repository to evolve into a fuller content and context system, or creative engine.

Likely future capabilities include:

- A front-end editor for non-technical contributors
- Built-in brand guideline enforcement
- Contextual retrieval across products, campaigns, collections, and assets
- Shopify sync for product metafields
- Graph-style relationships between brand content, assets, products, campaigns, and channel outputs
- Integration adapters for web, ads, email, CMS, and other publishing surfaces

## Summary

Carbolance Space is best understood as a canonical brand library and content operations base. It brings together product copy, brand standards, campaign thinking, website content, SEO guidance, and asset conventions in a format that is easy for both humans and AI agents to maintain.

The README gives the quick entry point, but this document captures the broader shape: a Markdown-based single source of truth that is preparing to become a richer creative engine and integration hub.
