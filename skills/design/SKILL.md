---
name: design
description: Design or change an architecture or infrastructure diagram and animate how it behaves (a request, a login, a failover, an autoscale) with the Diagram Motion tools. Use when the user asks for an architecture diagram, a platform or cloud diagram, a flow explained step by step, or an animated explainer of how a system works.
---

# Designing with Diagram Motion

The `diagram-motion` connector edits the diagram the user has open in the Diagram Motion app, and the app shows it live. You do the thinking; the connector places things, checks the rules and keeps every edit undoable. The user watches the diagram appear, and the app is read only while you work.

You never choose, create or name a file. The user opens or creates the diagram in the app (New diagram asks them where to save it) and you work on that one.

## Before you touch a tool

1. **Open it.** Call `open_diagram`. It shows the diagram the user has open. If nothing is open it tells you what to ask them to do in the app; do that, do not make a file yourself.
2. **Ask first.** A good diagram needs the user's answers to six questions: purpose, audience, scope, components, scenarios, detail. If the user has not given them, ask all six in one message, with your own suggestion beside each so they can just agree. Edits to an empty diagram are refused until `set_brief` has them, so do not guess. Only if the user cannot be asked (they said not to, or you cannot reach them) fill the answers yourself, start each with "Assumed:", pass `assumed` true, and tell them what you assumed when you finish.
3. **Read the guide.** Call `get_guide` with no topic for the workflow, then the topics `richness`, `screens` and `scenarios` before you build scenarios. Topics: start, ask, design, richness, pages, scenarios, screens, facts, example, vocabulary, packs.
4. **Check facts for anything real.** For a real cloud service, product, IAM role or network behaviour, read the vendor's current official documentation first, cite it in a `note` panel, and mark your own design choices as design choices. Names change; do not draw from memory.

## Building

- `list_packs`, then `list_component_types` with a `query` (that is the argument's name) for each thing you need. Never invent a type. If a vendor pack is not installed, or the user names a type no pack has, use the closest generic type with the real name in the label, and tell the user at the end they can download the vendor pack in the app's Settings.
- `list_packs` also shows vendor packs that exist but are not downloaded (AWS, Azure, Google Cloud, Atlassian, HashiCorp, logos, CNCF). If the diagram needs one, tell the user which pack, show its terms link and what the terms say, and ask: download it (yes) or use generic types (no). Only after a clear yes about that pack, call `download_pack` with `agreed_by_user` true and their own words in `user_said`. A general "go ahead" is not a yes. The app records that they accepted in chat. On a no, build with generic types.
- For the user's own icons or services, `create_pack` makes a custom pack (a name per component, and an icon from an .svg or .png path they give you, SVG you drew, or none for a name tile). Use the types it returns in `add_component`. `update_pack` changes one, `delete_pack` asks the user to confirm. Never draw or fetch a real vendor's logo. Read `get_guide` topic `packs` first.
- `run_tools` takes edit tools only: call `check_diagram`, `get_diagram` and `finish` on their own.
- `set_title`, then one `run_tools` call for the structure: containers first, then components with `parent`, then connectors. Choose every id yourself (lowercase, digits, hyphens) so later calls can refer to them.
- `tidy_layout`, `check_diagram`, fix every problem, then `get_diagram` and read the whole.
- Scenarios make the diagram move: `add_scenario`, then `add_step` per step with hops, focus, a caption and the state it changes. One idea per step. Use `get_guide` topic `scenarios`.
- One file holds up to 8 pages, one diagram per view of a product (network, token exchange, user journey): `add_page`, `set_page`, a brief for each, and look at every page before `finish`. Use `get_guide` topic `pages`.
- Make it rich, not bare boxes: real names in labels and state (repo, app, image tag, revision), a terminal or browser screen where a person acts or a tool has a UI, a second scenario linked with `opens`, and a facts or stats panel. Use `get_guide` topic `richness`.
- Call `finish` when you are done so the user can edit again. If `finish` is not called the app frees itself after a few minutes of silence, and the user can press Take over at any time; if that happens, stop and ask before continuing, then call `open_diagram` to resume.
- If the user has unsaved changes in the app, edits are refused until they save: ask them to.

## Rules that matter

- Labels about 14 letters, subtitles about 17 (a card that shows a screen is wider), a word or two on a connector. Put detail in captions.
- Meaning, not colour: choose connector roles and message kinds; the theme owns every colour.
- Edit rather than rebuild: for a change, `open_diagram`, then the smallest edit.
- Finish by telling the user what you made, what you verified and from which source, which parts are design choices, and what you left out.
