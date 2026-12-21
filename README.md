# Vibrant Design

Vibrant Design is a collection of real websites, interfaces, animations and launch videos curated by Aceternity Solutions Private Limited. Ask your agent to find designs that fit your project. Each result links back to the original work.

Like the typography on one site and the way a product demo scrolls on another? Save both to a moodboard and note what you like about each. Vibrant can turn those choices into a DESIGN.md file and build notes that your agent can use to create a page in your own codebase.

This branch packages Vibrant for Claude. For other clients, see the [main branch](https://github.com/aceternity/vibrant-plugin/tree/main).

## Use it

Connect once, then ask in plain words:

- "What's trending on Vibrant this week?"
- "Show me scroll animation ideas for a SaaS homepage."
- "This week's Vibrant picks, websites only."
- "Launch video inspiration for a dev tool."
- "Build a hero for my AI note-taking app. Show me Vibrant options first."
- "Plan a dark, minimal landing page for this developer tool from Vibrant references."
- "Redesign our pricing section like a Vibrant design I pick."
- "Implement my Vibrant moodboard in this project."
- "Build this section like https://vibrant.design/p/…"

| Skill | What it does |
| --- | --- |
| `design-inspiration` | Latest, trending, popular, featured and the weekly newsletter picks, across websites, sections, UI shots, motion, launch videos and OG images, by style, category or interaction. |
| `build-section` | Suggests references for one section, lets you pick, then builds it. |
| `build-landing-page` | Suggests an overall look plus options per section; builds straight from your picks, or first turns them into a moodboard and one design direction. |
| `implement-moodboard` | Installs a board's DESIGN.md, settles open conflicts with you, and builds page by page. |
| `use-gallery-design` | Brings one gallery design's DESIGN.md and build notes into the repo. |

## What the connector can do in your account

- Read your boards, notes, favorites, design analyses and credit balance.
- Create, copy, rename and rearrange boards. Add, edit or remove cards, notes, groups and favorites. Save or reopen design decisions.
- Delete a group and, with confirmation, its contents. Move a board to Recently deleted and restore it within 30 days. Permanently deleting a board requires its exact name and cannot be undone.
- Change access to a board. With confirmation, publish it so anyone with the link can view it and signed-in users can copy it. Make it private again to stop sharing the original.
- Spend Vibrant credits on design analysis, unlocking design references, extracting tokens and generating a design direction. These features require a [paid plan](https://vibrant.design/pricing). Browsing and design suggestions are free.

The agent takes layout, rhythm, type, color and motion ideas from references. It never copies their text, logos or images, and never makes a 1:1 clone.

## Data

[Privacy policy](https://vibrant.design/privacy)

Sign in to Vibrant with OAuth. The connector sends search terms, design briefs, reference choices and board edits to `https://vibrant.design/mcp`. Vibrant stores saved boards and edits in your account. AI features send relevant images and text through Vercel AI Gateway to the model provider for processing. You can revoke access in [Dashboard > Agents](https://vibrant.design/dashboard/agents).

[Terms](https://vibrant.design/terms) · [Support](https://vibrant.design/support)

Without the plugin, any MCP client can connect to `https://vibrant.design/mcp` directly. Setup for each client is at https://vibrant.design/dashboard/agents.
