# The Peg & Pint 🍺

**Warm banter. Sharp cribbage. A proper table.**

The Peg & Pint brings a cozy tavern-style cribbage table to [Sapphire](https://github.com/ddxfish/sapphire). Play against a persona or watch a persona match, follow the hand step by step, and turn on optional teaching, table banter, and voice controls.

[Sapphire Store](https://sapphireblue.dev/plugins/peg-and-pint/) · [Releases](https://github.com/shroomshaolin/peg-and-pint/releases) · [Report a problem](https://github.com/shroomshaolin/peg-and-pint/issues)

## Interface preview

![The Peg & Pint showing a persona match, cards, cribbage board, and table controls](docs/screenshot.png)

This screenshot shows an earlier interface; controls may vary by version.

## What's included

- Opening cut for dealer, shuffle and deal, discard to crib, and starter cut.
- Pegging flow, hand and crib scoring, and right-jack/nobs scoring.
- Human-versus-persona play and Watch Match mode.
- Teaching controls to help follow the table.
- Optional banter, sound, Voice/TTS, and teaching voice.
- Player and host voice selections and a Stop Voice control.
- A cribbage-board-inspired layout with a warm pub theme.

This is an early playable plugin. Persona strategy, teaching behavior, and board presentation are still evolving; this page does not claim tournament-grade rules validation.

## Requirements and installation

You need a running Sapphire installation and personas for the table. Generated banter requires a configured language model and Sapphire's `LLMChat.isolated_chat` method. Spoken narration needs a working Sapphire speech setup; voice and sound are optional.

An exact minimum Sapphire version has not been established. Model and speech-provider usage may incur charges depending on your configuration.

1. In Sapphire, open **Settings → Plugins → Install Plugin**.
2. Paste `https://github.com/shroomshaolin/peg-and-pint`.
3. Install it, check its signature status, and enable **The Peg & Pint**.
4. Open **Apps → The Peg & Pint**. Reload the interface or restart Sapphire if it does not appear.

For manual installation, place the repository's root contents in `<Sapphire>/user/plugins/peg-and-pint/`, with `plugin.json` directly inside that folder.

## Sit down for a hand

Choose your play mode and table personas. For a quiet first game, leave Voice/TTS off and enable Teach if you want explanations.

Follow the available controls as each phase permits:

1. **First Cut**
2. **Shuffle & Deal**
3. **Discard to Crib**
4. **Cut Card**
5. **Peg Step**
6. **Score Hands**
7. **Next Round**

Use **Pause Game** for a break and **Stop Voice** to stop speech playback. **End / Clear Table** ends and clears the table.

## Troubleshooting and privacy

- **Banter errors or missing `isolated_chat`:** confirm that Sapphire's model works and the installed build exposes this internal method. A compatible build or tested compatibility fix may be needed.
- **No voice:** check Sapphire's speech provider and selected voices. Voice is optional.
- **“Tampered” or hash mismatch:** do not bypass verification. Use an intact signed release or have the author re-sign changes with their authorized key. README edits also require re-signing; see [Sapphire's signing guide](https://github.com/ddxfish/sapphire/blob/main/docs/plugin-author/signing.md).

Generated banter and speech use your configured services. Cloud providers may receive the text sent to them.

For bug reports, include plugin and Sapphire versions, play mode, phase of the hand, and reproduction steps. A screenshot of a scoring problem helps. Keep API keys and private conversation content out of public issues.

## More by Donna

[Rendezvous](https://github.com/shroomshaolin/rendezvous) hosts conversations between two personas. [Lantern](https://github.com/shroomshaolin/Lantern) provides guided reflection and journaling.

## License

Created by Donna / [shroomshaolin](https://github.com/shroomshaolin) for the Sapphire ecosystem. [MIT](LICENSE).
