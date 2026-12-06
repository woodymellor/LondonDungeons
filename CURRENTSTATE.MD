# LondonDungeons — Current State

Updated 6 December 2026.

## Implemented
- Separate public repository woodymellor/LondonDungeons, imported from personal Iron Journal fork; original repository unaffected.
- GitHub Pages deployment at https://woodymellor.github.io/LondonDungeons/; hash routing and publicPath /LondonDungeons/. GitHub Actions builds PWA with Node 18 and frozen Yarn lockfile.
- Inherited campaign, character, journal, challenges, world, encounter, clocks, Menace tracks, coloured ascending resource bars, local autosave and JSON backups. These still use Ironsworn rules; they are not a Riftbreakers combat engine.
- Cards tab at /#/cards: src/pages/Cards.vue, src/router/routes.ts and src/layouts/MainLayout.vue.
- Independent card data in src/data/ways-abilities.json: 180 indexed abilities, 15 per Way. Fields include stable ID, name, Way, combat/prime/utility type, Aether, range, action, defence, source page and optional effect.
- Search and Way/type filters; responsive dark fantasy cards with Way-specific accent colours and symbols, circular Aether cost, serif titles and hover effects. User approved the design.
- Effect summaries committed for Arcane, Arrow, Bastion, Blade and Death: 75/180. Remaining 105 explicitly display pending summaries. Original abstract zone ranges retained.

## Not yet implemented
Remaining seven Ways' effects; character ability pools; 12-slot loadouts; five-card hands; Aether expenditure; weapon/Prime rules; Riftbreakers party and enemy AI; loot; exploration generators; map integration. No automatic combat resolution yet.

## Verification
Card counts and presence of effect fields checked against repository JSON. Latest gameplay commit daa0ce0bda7f7cac4ca1733629202fd397a2ef45; deployment run 47654806632 was in progress when checked. User liked the visual redesign. Full source-to-card accuracy audit, mobile testing, persistence and browser regression tests remain outstanding. Inherited branding still needs updating.
