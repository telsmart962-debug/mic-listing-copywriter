---
name: mic-listing-copywriter
description: Create Made-in-China B2B listing copy from product images, a product name, a specification-table image, and a target market. Use when the user needs 20 differentiated product titles, three concise selling points, three short FAQs, and a headline-led product introduction; accept a specific country or a defined regional market, and stop immediately when any required input is missing or unreadable.
---

# Made-in-China Listing Copywriter

Create a complete, evidence-based listing copy package for a single product.

## Required Input Gate

Before researching, analyzing, or drafting, verify that the current request contains all four items:

1. At least one readable product image.
2. A clear product name.
3. A readable product information or specification-table image.
4. A clear target market, supplied as either a specific country or a defined regional market such as Africa or West Africa.

Treat an inaccessible attachment, an unreadable specification image, an undefined market such as `overseas` or `global`, or a reference to material that is not available in the current context as missing input. Accept explicit regional markets such as `Africa market` without requiring a country.

If anything is missing, stop. Do not browse, infer parameters, produce a partial package, or reuse an older product's facts. Reply only with a concise checklist naming each missing or unreadable item and ask the user to provide it.

If the images, product name, and specification table conflict about product identity, state the conflict and stop for clarification.

## Evidence Rules

- Build a private fact list from the product name, readable specification table, and clearly visible product details before writing.
- Use the target country or regional market to localize buyer scenarios and vocabulary, not to imply certification, road legality, customs clearance, or proven popularity.
- Preserve exact model names, dimensions, power, voltage, payload, battery, range, materials, accessories, and configuration terms as supplied. Do not normalize a value into a different claim.
- Never invent or assume performance, certification, warranty, price, MOQ, lead time, after-sales support, factory status, OEM/ODM capability, or shipping terms.
- Do not use unsupported claims such as `best`, `No. 1`, `lowest price`, `hot selling`, `factory direct`, `heavy duty`, `long range`, or `certified`.
- When a useful statement depends on configuration, use cautious language such as `available configurations are subject to confirmation`.

## Output

Write customer-facing copy in English unless the user explicitly requests another language. Keep any operator notes in the user's language.

### 1. Product Titles

Generate exactly 20 numbered titles.

- Keep the product's core category phrase in every title.
- Make each title meaningfully distinct through supported specifications, visible structure, application, buyer type, procurement intent, or target-country positioning.
- Lead with the strongest searchable product phrase, then add one or two supported differentiators.
- Favor natural B2B search language over keyword stuffing, empty superlatives, or awkward repetition.
- Do not create fake SKU differences. When the source material supports only one configuration, vary search intent and application without implying different hardware.

When the user explicitly asks for current platform research, or the product category is unfamiliar enough that reliable title phrasing is unclear, inspect read-only Made-in-China search results before drafting. Treat competitor titles as pattern evidence, not as factual evidence about the user's product.

### 2. Product Features

Write exactly three brief bullets. Format each as `Feature heading: buyer-relevant benefit.` Keep each bullet to one sentence and ground it in the supplied evidence.

### 3. FAQ

Write exactly three short question-and-answer pairs related to the product and likely B2B purchase decisions. Keep each answer to one or two sentences. Choose questions supported by the supplied material; do not promise customization, compliance, delivery, warranty, or after-sales service unless documented.

### 4. Product Introduction

Write:

- `Main Headline:` one concise, interest-building headline.
- `Subheadline:` one sentence connecting the product to a buyer outcome or application.
- `Introduction:` one compact paragraph of roughly 45-80 words using only supported facts.

## Final Check

Before responding, verify all of the following:

- There are exactly 20 titles, three feature bullets, and three FAQ pairs.
- The introduction contains a main headline, subheadline, and short paragraph.
- The product identity, specifications, and target market match the current inputs.
- Every quantitative or compliance-related claim is traceable to the supplied specification table.
- No title or section introduces an unsupported promise.

Return the finished package directly without explaining the drafting process.
