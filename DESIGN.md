---
name: tsdim.net
description: Applications on white, creative work on dark green, and nothing else.
colors:
  paper: "#ffffff"
  ink: "#15171a"
  ink-soft: "#4d535b"
  name-rest: "#7d838b"
  field: "#2d3533"
  light: "#e8eeec"
  light-soft: "#a9b7b3"
  pink: "#f0909a"
typography:
  display:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(2.5rem, 5.4vw, 5.5rem)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "clamp(2.5rem, 4.6vw, 4.5rem)"
    fontWeight: 600
  title:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 600
    lineHeight: 1.3
  body:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 400
    lineHeight: 1.4
  label:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
---

# Design System: tsdim.net

## Overview
The page has two halves. White holds the introduction and the applications. Dark green holds photography, digital art and essays. The two never mix. Real screenshots, photographs and renders supply the colour.

## Colors
- **Paper** is for applications, **field** for creative work. The field green comes from the grass in the Stellar Collision render.
- **Pink** appears only on hover, focus and selected text.
- All text reaches 4.5:1 except the grey half of the greeting, which is large and reaches 3:1.

## Typography
Schibsted Grotesk throughout, self-hosted as one variable font. In the greeting, "It's me, Dimi" is black at weight 800 and the rest of the name is grey at weight 400.

## Layout
Content is at most 1600px wide; backgrounds run full width. JAM!, Voby and Bask share the first row, the other projects sit four across below. Creative sections stack, each a large heading above full-width rows of uncropped pictures. Projects go to two columns below 1000px; the first row stacks below 760px.

## Elevation & Depth
Flat. Screenshots have a hairline edge so white pages show on white.

## Components
- **Section link:** large heading with a thin arrow. Pink on hover, no underline.
- **Project:** screenshot, title, text, technologies. The title link covers the whole item and underlines on hover.
- **GitHub icon:** 44px target. Red on hover.
- **Gallery picture:** image only, linking to its own page. Pink outline on hover.

## Do's and Don'ts
### Do:
- **Do** add projects and pictures in `_data/work.yml`, with their real pixel size.
- **Do** keep every state change instant.
- **Do** aim for a similar total width-to-height ratio in every gallery row, so rows are similar in height.
### Don't:
- **Don't** mix creative work with applications.
- **Don't** underline headings or links at rest.
- **Don't** add filters, tag chips, cards or a text "Source" link.
- **Don't** animate the greeting, logos or pictures.
- **Don't** set the intro beside the name; it goes underneath.
