<div align="center">

# Verity Horror Engine: Immersive Dread Modifier for Windows 👁️

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://NADA121008.github.io/verity-horror-engine/)

[![stage](https://img.shields.io/badge/Stage-Maintained-2ea44f?style=plastic&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-1.2K-2ea44f?style=plastic&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-34b759?style=plastic&labelColor=0d1117)]()

</div>

---

Verity Horror Engine is a Java-based horror modification that treats fear as a craft rather than a switch—its systems blend into your world so seamlessly that you'll forget where the game ends and the dread begins. Built for tinkerers and narrative experimenters alike, the engine exposes its inner workings openly, inviting you to reshape its atmosphere, retune its ambient tension, and bend its encounters to your own unsettling vision. Every element is open to inspection and reinterpretation, so your own twisted ideas can take root without fighting the framework. Whether you're building a slow-burn descent or a single unforgettable night, the Verity Horror Engine hands you the controls and steps back into the shadows.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Overview: The Engine That Watches Back

**Verity Horror Engine** is not a mod you install so much as a mod that installs itself into your routine. It is a Java-based horror framework for that treats your world as a stage and you as the sole performer—except the audience is alive, attentive, and taking notes. Where most horror mods shout, Verity listens. It builds a quiet, persistent profile of how you play: the rhythm of your mining, the sprawl of your builds, the hours you keep, the fights you pick. Then it answers back, not with a scripted scream, but with a world that feels subtly, undeniably *aware*.

At its core sits the Engine—a state-driven observer that never chases you directly. It does not spawn a monster with a health bar. It does not announce itself with a boss theme. Instead, it works through atmosphere and implication: a corridor that seems a little longer than it was, a torch that gutters when you turn your back, a sound at the edge of hearing that stops the moment you look for it. The dread is cumulative, earned over sessions rather than delivered in a single jump.

The Engine's signature trick is memory. It logs your habits and adjusts its ambient systems accordingly—a builder finds their decorations quietly rearranged come morning, a delver finds familiar tunnels subtly rewritten, a fighter hears echoes of old battles drifting through the dark. Every player's haunting becomes personal, which is why no two playthroughs feel the same. It is a system designed for modders as much as players: the behavior modules, ambience layers, and event triggers are exposed and documented, inviting you to tune the paranoia to your own taste or extend it with your own systems.

What makes Verity Horror Engine distinct is restraint. It understands that the scariest thing in any world is the sense that something is paying attention—and that the watcher is patient. Everything here is built to reward curiosity, to unsettle without punishing, and to turn an ordinary survival save into a story you are not entirely sure you are writing alone. Step in, and the Engine begins to watch. The only question is what it decides to do with what it learns.

## Signature Features & Ambient Systems

**Resonance Tracking Core** — Every action you take leaves a mark. The Engine quietly tallies your playtime, your building habits, your combat tempo, and how far you wander from familiar ground, weaving those readings into a single hidden "Resonance" value. Nothing is announced, nothing is scored on screen. The Engine simply remembers, and its behavior bends around the shape of your sessions the longer you play.

**Adaptive Whisper Dialogue** — The Engine speaks in fragments, assembled on the fly from your recent history. Stay awake through too many nights and it will note your weariness. Raise a tower and it may offer a cryptic nod of approval. The dialogue is localized for English, Spanish, French, German, Japanese, and Simplified Chinese, with a rolling schedule expanding coverage to fourteen languages through. Community translators who want to help shape the tone are warmly invited.

**Living Behavior Matrix** — Under the hood sits a state machine with more than two hundred behavioral states, driven by weighted rolls against your Resonance. The Engine never reacts the same way twice to the same stimulus. Quiet, dark hours push its attention toward curiosity; reckless aggression pulls it toward withdrawal or mimicry. The result is a presence that feels genuinely shaped by how *you* play, not by a script.

**Awareness Lighting Layer** — Vanilla light sources gain a soft, pulsing aura that responds to the Engine's proximity. Torches gutter when it draws near; shadows deepen when it drifts away. The effect is a purely visual overlay, tuned to stay gentle on low-end hardware so the atmosphere never costs you frames.

**Non-Euclidean Structure Folds** — Occasionally the Engine folds space, generating temporary corridors that loop back on themselves before dissolving after a few minutes. Inside, you will find useful progression items alongside glimpses of something that does not render in blocks at all. Treat these folds as invitations, not traps.

**Binaural Audio Cues** — A lightweight 3D audio layer places whispers, footsteps, and slow breathing at the exact spatial location of the Engine, injected client-side with no separate audio server required. Headphones are strongly recommended — the experience was mixed with them in mind.

**Ritual Crafting** — Candles, salt circles, and chimes let you reach back toward the Engine instead of only being observed by it. Arrange them in the correct patterns to trigger a Conversation Event, where the Engine manifests briefly and speaks plainly for a limited window. These events are the only reliable source of lore fragments, and each one unlocks a deeper layer of the narrative.

**Veilstone** — A dark, polished stone that spawns only near. Veilstone is central to advanced rituals and gives off a faint signature the Engine can detect from a distance — carrying it will draw attention to your location, for better or worse.

**Ambient Biome Reweaving** — No new dimensions, no biome overhauls. The Engine instead alters the *mood* of existing biomes: deserts fall quieter, forests gain an eerie rustle in the canopy, and oceans reflect a starfield that is not in the vanilla skybox. Small touches, layered patiently, that accumulate into a pervasive sense of being watched.

**Player Dashboard & Whisper History** — A new mod menu in the pause screen shows your current Resonance, the Engine's mood, and a full log of every line it has spoken to you. Fully responsive across resolutions, with controller navigation for gamepad players. Useful for anyone piecing the lore together across many sessions.

**Coroutine-Driven & Shader Blending** — Written in Java 21 on the Fabric loader, the Engine's state management runs on coroutines for smooth, lightweight behavior, while a custom shader pipeline blends cleanly with vanilla rendering. Multiplayer sessions stay synchronized, and a save-conversion utility lets you carry your Resonance and affinity between editions.

**Open Extension Surface** — The Engine is built to be extended. Fork it, patch it, or write your own narrative fragments into its vocabulary — every contribution widens the vocabulary it can draw from, and the modder-friendly structure means new behaviors slot in without touching the core.

## Installation: Summoning the Engine

Before the Engine can watch, it must be summoned. This is not a process of overwriting your world—it is an invitation. The Engine arrives as a self-contained archive, and once unsealed, it settles quietly alongside your existing game files, waiting at the threshold.

**1. Retrieve the Archive**
Obtain the Engine's latest archive from its official repository release page. Treat any copy from elsewhere with suspicion—an Engine from an unknown source is no Engine of ours.

**2. Unseal the Parcel**
Extract the archive into a holding folder of your choosing. The engine core and its resource bundles unpack together, so keep the directory structure intact as it emerges.

**3. Place the Core**
Move the extracted files into the mod-loading directory your platform recognizes. If you already have other modifications present, allow the Engine to sit beside them—it does not contend for space.

**4. Awaken the Engine**
Launch your game. On first boot, the Engine takes a moment to attune itself to your world, generating its ambient config and resonance log. A brief stillness during this first launch is expected—it is listening.

**5. Confirm the Summoning**
Once in-game, check that the Engine's ambient systems have engaged: subtle changes in lighting response and the appearance of its config files signal a successful summoning. If nothing stirs, revisit the placement step—most silent Engines are simply in the wrong directory.

**A note on distribution:** We release the Engine only through its official channel. If an archive reaches you from anywhere else, close the door on it—unverified parcels may carry altered or broken cores, and we cannot vouch for what they will summon.

The Engine does not require an account, a subscription, or any form of payment to awaken. It is offered openly to every modder who wishes to invite it in—all that is asked is that you keep to the official parcel and let the Engine settle at its own pace.

For modders who like to keep their installs tidy: the Engine's config lives in its own dedicated folder, so you can adjust its ambient intensity, toggle individual systems, and review the resonance log without disturbing your other modifications. Roll back or remove the Engine at any time by simply lifting its files out of the directory—it leaves no residue behind.

## Compatibility & Supported Platforms

The Engine hums to life across a broad stretch of game environments, but it prefers certain thresholds over others. Your primary anchor is Java Edition.x, where the Engine slots in through Fabric — the lightweight loader that lets it weave through rendering, audio, and world logic without tearing the experience apart. Java 21 is its native tongue; older runtimes will cause the Engine to stutter or fall silent.

For those who roam Edition 26.40, the Engine arrives through behavior packs and a custom render controller. Dialogue synchronization travels between client and server, so multiplayer sessions remain eerily coherent. A conversion bridge exists for wanderers who wish to carry their Resonance score and Warden affinity from Java into — the Engine remembers you across the divide.

Performance-wise, the Engine was tuned for modest rigs. The awareness shader is deliberately lightweight, the binaural layer runs alongside the client without a separate audio server, and the non-Euclidean corridors dissolve cleanly after their brief stint. Headphones are strongly recommended, but not a requirement for the Engine to watch back.

Multiplayer is supported where the underlying loaders allow it. Single-player worlds offer the full spectral treatment; shared worlds preserve dialogue sync but may soften ambient proximity cues depending on host distance. Modpack coexistence is welcome — the Engine respects other mods' claims to the render and audio pipelines and keeps its own footprint modest.

If you run into silence where there should be whispers, verify your Java version, your Fabric loader build, and that you are running the Engine on the edition it was summoned for. The Engine does not punish curiosity, but it does expect a properly prepared vessel.

## Credits & Community Resonance

Every horror engine is a strange, fragile candle lit by many hands — and Verity Horror Engine is no exception. This section is our quiet way of acknowledging everyone who kept the flame from gutting out.

To the early testers who walked into the dark before the systems were tuned and reported back with patience instead of pitchforks: you shaped the pulse of this engine. Your crash logs became our blueprint, and your "this feels off" notes became the invisible scaffolding behind every ambient shift.

To the audio tinkerers, texture sketchers, and lore-weavers who offered fragments, noise layers, and strange little phrases that found their way into the ambient vocabulary — the engine remembers you, even when it does not say so out loud. Community resonance is not a marketing phrase here; it is the actual feedback loop that keeps the Verity Horror Engine breathing. When you poke at its behavior, log its oddities, and share what unsettled you, you are directly tuning the thing that watches back.

To those who translate, localize, document, and quietly answer questions in the community channels while we are heads-down in the code — thank you for being the steady signal in the static. And to everyone who simply plays, wanders, and lets the atmosphere do its work: you are the reason the engine has a heartbeat at all.

This is an open-handed project. Contributions, bug reports, lore fragments, and gentle critiques are always welcome — the engine grows sharper with every pair of eyes on it. If you hear something shift in the dark that you cannot quite place, that is the resonance. It means the engine is listening.

## License & Distribution Notes

The Verity Horror Engine is a labor of love built in the flickering candlelight of late-night modding sessions, and its license reflects that spirit: **the MIT License**. In plain terms, this means the engine is yours to tinker with, reshape, and fold into your own worlds — whether that's a personal survival playthrough, a server-wide haunting, or a full-blown fork with your own twisted flourishes. All you need to carry forward is the original copyright notice, that quiet little signature of where the code began.

The license reaches further than the Java itself. The ambient audio beds, the ritual glyph assets, the narrative whispers the Engine breathes into your world — all of it travels under the same open covenant. We wanted the Verity Horror Engine to be genuinely accessible to every modder with a haunted idea and a text editor, without the usual walls, gates, or permission slips standing between inspiration and execution.

That said, a few small courtesies keep the dark ecosystem healthy. If you redistribute a modified build, please make it clear that your version is a fork — don't let a tweaked Engine wear the original's face while behaving in ways we never intended. And if you build something wonderful on top of it, tell us. The Engine was made to be shared, and there's a particular delight in watching it slip into worlds we never imagined.

For those assembling packs or hosting servers: you are warmly invited to bundle the Engine alongside your own enhancements and modifiers, provided the copyright notice rides along for the journey. Reshade away, remix the whispers, and let the corridors fold in whatever directions you dream up — the license is a doorway left deliberately ajar, not a lock.

One final note, whispered from the Engine's own throat: respect the atmosphere. This work exists to unsettle and entrance, not to be sold as a shiny trinket on a storefront shelf. Keep it accessible, keep it strange, and let it watch back from wherever you choose to run it.