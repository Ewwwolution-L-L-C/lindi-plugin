---
name: build-from-lindi
description: Turn a Lindi design into code, or compare code with its Lindi design. Use when someone asks to build, implement, code or match a screen or component designed in Lindi.
---

# Build from a Lindi design

The design is the source of truth for how a screen looks. The project's own code is the source of truth for how it is written.

## Read the design first

1. Find the screen: `get_open_files` and `get_selection` for what the person has in front of them in Lindi, or `find_files` then `list_screens`. `resolve_file` finds the screen that a code file implements.
2. Call `get_design_context` for the screen's structure and `get_variable_defs` for its colours, type and spacing.
3. Call `get_components` to learn which parts are components, and use `get_screenshot` then `read_screenshot` to see the screen.
4. Call `get_prototype` when the screen leads to others, so the navigation is built too.

## Write the code

1. Look at the project first. Use its framework, its existing components and its own design tokens.
2. Map each Lindi variable to the project's matching token. Where none matches, say so and ask before adding one.
3. Reuse an existing component when a Lindi component clearly corresponds to it. Do not write a second version.
4. Take text, spacing and sizes from the design, not from memory of the picture.
5. For an icon or picture, use `get_export` or `get_image` instead of drawing a replacement.

## Check your work

Compare the running screen with the design's screenshot. List any difference you left in on purpose and why. Do not change the Lindi file to match the code unless the person asks.
