---
name: TU/e
extends: base
version: "1.0.0"
colors:
  primary:
    docyardHue: 359
    hex: "#c52023"
  secondary:
    docyardHue: 359
  tertiary:
    docyardHue: 359
  quaternary:
    docyardHue: 359
  status:
    info:
      docyardHue: 258
    success:
      docyardHue: 150
    warning:
      docyardHue: 75
    error:
      docyardHue: 27
  surface:
    light: "#ffffff"
    dark: "#121515"
    slate: "#1a1e1e"
  chromaScale: 1
typography:
  fonts:
    display: '"Montserrat", "Poppins", ui-sans-serif, system-ui, sans-serif'
    body: '"Lato", "Carlito", ui-sans-serif, system-ui, sans-serif'
    mono: '"JetBrains Mono", ui-monospace, monospace'
  link: "https://fonts.googleapis.com/css2?family=Montserrat:wght@500..800&family=Lato:ital,wght@0,400;0,700;0,900;1,400;1,700&family=JetBrains+Mono:ital,wght@0,400;0,500;0,700;1,400&display=swap"
ui:
  text-dimmed:
    light: "#656e6d"
    dark: "#8b9493"
  text-muted:
    light: "#48504f"
    dark: "#a9b2b1"
  text-toned:
    light: "#2b3130"
    dark: "#d6dcdb"
  text:
    light: "#181b1b"
    dark: "#d6dcdb"
  text-highlighted:
    light: "#0d0f0f"
    dark: "#ffffff"
  text-inverted:
    light: "#ffffff"
    dark: "#121515"
  bg:
    light: "#ffffff"
    dark: "#121515"
  bg-muted:
    light: "#f6f7f7"
    dark: "#1a1e1e"
  bg-elevated:
    light: "#f1f3f2"
    dark: "#1c2120"
  bg-accented:
    light: "#e3e6e5"
    dark: "#2b3231"
  bg-inverted:
    light: "#181b1b"
    dark: "#eaeeed"
  border:
    light: "#e3e6e5"
    dark: "#2b3231"
  border-muted:
    light: "#eef0ef"
    dark: "#222828"
  border-accented:
    light: "#9aa1a0"
    dark: "#48504f"
  border-inverted:
    light: "#181b1b"
    dark: "#eaeeed"
  radius: "0rem"
  container: "100%"
  header-height: "4rem"
  primary:
    light: "#c52023"
    dark: "#ef4a4d"
  secondary: "var(--ui-primary)"
  tertiary: "var(--ui-primary)"
  quaternary: "var(--ui-primary)"
layout:
  navigation: header
  breadcrumbs: inline
  network:
    mark: "P8N"
    label: "documentation"
    url: "https://tue-p8n.github.io/"
    links:
      - label: "Deformops"
        to: "https://tue-p8n.github.io/deformops/"
      - label: "PTWM"
        to: "https://tue-p8n.github.io/ptwm/"
      - label: "Torchmatch"
        to: "https://tue-p8n.github.io/torchmatch/"
      - label: "Unitrack"
        to: "https://tue-p8n.github.io/unitrack/"
  search:
    style: button
  sidebar:
    title: section
  toc:
    placement: rail
    bottomPlacement: rail
    title: "On this page"
  header:
    toggleSide: right
    menuDropdowns: false
  syntax: variables
---

# TU/e

The look of the TU/e research pages:
white paper with near-black ink,
and one institutional red
for links, small identity labels, the current entry in a list,
and the counters of numbered lists.
Dark mode keeps the same structure on a near-black ground
with the red lightened so links keep a 4.5:1 contrast.

Headings, labels, and buttons are set in Montserrat,
a stand-in for the heavy geometric face of the TU/e identity,
and running text in Lato.
Code is JetBrains Mono.
Corners are square, rules are hairlines,
and nothing casts a shadow.

Page titles are set in sentence case, in semibold Montserrat.
Section headings, groups, and labels are small tracked capitals.
Nothing is underlined or ruled for decoration.
Page content starts at the edge of the sidebar on every page, never centered.
In the sidebar, each group opens with a semibold heading in the display face.
Red marks identity, links, and position only.

`colors.chromaScale` is `1`.
