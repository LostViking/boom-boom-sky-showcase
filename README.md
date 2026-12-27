# Boom Boom Sky

**Android-first interactive fireworks game · Redot 26.3 · GDScript · AI-assisted development**

Tap anywhere in the night sky and a rocket rises toward your finger. Make a single firework, conduct an entire display with several fingers, or aim at the moon and see what happens.

![A colorful spherical firework, a ring of multicolored stars and a radiant Golden Willow bloom above the illuminated skyline.](media/hero.png)

I designed Boom Boom Sky as a peaceful, open-ended experience for children ages four and up. Five fireworks are available straight away, and ten more can be discovered through experimentation. Players can enjoy the sky, soundtrack and fireworks for as long as they like.

## Watch it in motion

![Traditional golden and colorful fireworks followed by a particle dragon and a phoenix that dissolves and rises again.](media/gameplay.gif)

*Free Play captured in the Redot desktop renderer from the approved v0.7.0 source. The silent GIF combines several staged gameplay sequences.*

### The sky has secrets

Certain fireworks react when they reach the moon. Saturn adds a ring, a miniature Jade Serpent coils around it, and Moon Duster can trigger a rare lunar transformation.

![Close-up gameplay showing Saturn's lunar ring, a jade dragon near the moon and Moon Duster's lunar reaction.](media/lunar-interactions.gif)

*Close-ups of actual rendered lunar encounters. The Moon Duster sequence uses a reproducible random seed.*

## What works today

### Fifteen fireworks, four collections

| Class | Fireworks |
| --- | --- |
| **Standard** · 5 | Chrysanthemum, Pixie, Firefly, Golden Palm, Silver Rain |
| **Special** · 4 | Moon Duster, Saturn, Heartbreaker, Rainbow Cascade |
| **Grand** · 2 | Golden Willow, Grand Finale |
| **Mythical Beasts** · 4 | Dragonfire, Jade Serpent, Stardust Unicorn, Phoenix |

Each variety has a distinct visual identity. The mythical creatures are animated formations of luminous particles with articulated wings, flowing bodies and distinctive motion. Phoenix even has a rebirth stage within the same firework.

### Discovery, selection and sound

- **Fireworks Shop:** Choose an owned firework or use weighted Random selection with independent filters for the four classes.
- **Observatory:** Browse a persistent discovery journal, see progress and reveal up to three increasingly helpful hints. Hidden rewards stay mysterious.
- **Radio:** Three project-composed tracks, city ambience, procedural firework sounds, playlist and repeat controls, independent volume and mute settings.
- **Free Play:** Responsive landscape layouts for phones and tablets, simultaneous touches, and hideable interactive buildings to keep the play space clear.

<table>
  <tr>
    <td width="50%"><a href="media/fireworks-drawer.png"><img src="media/fireworks-drawer.png" alt="Four Mythical Beast selection icons in the firework shop"></a><br><strong>Fireworks Shop</strong></td>
    <td width="50%"><a href="media/observatory.png"><img src="media/observatory.png" alt="Discovery Journal with an unrevealed reward, saved progress and a numbered circle diagram"></a><br><strong>Observatory</strong></td>
  </tr>
  <tr>
    <td width="50%"><a href="media/radio.png"><img src="media/radio.png" alt="Radio panel with music transport controls and three independent volume sliders"></a><br><strong>Midnight Radio</strong></td>
    <td width="50%"><a href="media/title-screen.png"><img src="media/title-screen.png" alt="Title screen with active Play buttons for Free Play and UFO Defense"></a><br><strong>Both modes unlocked</strong></td>
  </tr>
</table>

### UFO Defense · v0.8.0

Discover all ten hidden fireworks in Free Play to unlock UFO Defense. Defend five buildings, repair damaged ones with a Special firework, or take aim at the saucer itself.

#### Intercept a bomb

Launch a Standard firework ahead of the falling bomb. When the burst catches it, the building below stays safe and the score jumps by 100.

![A Standard firework bursts in the path of a falling bomb, intercepting it above the skyline.](media/ufo-intercept.gif)

#### Trigger a Scatter Burst

A Grand firework knocks 10 points off the UFO’s shield. Watch the saucer move to the center and fire back with five lights, one for each lane.

![A golden Grand firework hits the shield. The UFO launches five glowing projectiles that spread out over the buildings.](media/ufo-scatter-burst.gif)

Players can pause, leave and resume a challenge. Defeating the UFO triggers Plasma Finale, the saucer’s destruction animation. I playtested both Scatter Burst and Plasma Finale on Android, including the revised finale sound.

## How it works

- **Data-driven varieties:** Stable firework IDs define visual parameters, sounds, categories, selection weights and interactions.
- **Particle rendering:** Procedural geometry and shaders create explosions, trails and fully animated mythical silhouettes. Adaptive quality and bounded lifetime management retain recognizable effects during busy displays.
- **Independent resource budgets:** Concurrent rockets, explosion slots, rendered instances and audio voices are limited independently, so rapid multitouch cannot create unbounded work.
- **Event-driven reactions:** Successful primary detonations trigger environmental reactions and update discovery evidence. Versioned saves retain compatible progress and owned rewards.
- **Touch and layout:** Per-finger input routing separates gameplay from UI controls, with safe-area-aware layouts and consistent selection across categories.

[Read the architecture, profiling results and discovery-design notes](docs/architecture.md).

## What playtesting taught me

At a school Christmas event, I let children try Boom Boom Sky on a shared device. They used their fingers and palms to launch fireworks, tried patterns and timing, and aimed at the moon to see what would happen. Some came back to play again. I observed this in a group setting, so I cannot say which discoveries were made independently.

In an earlier Android family test, I noticed that rapid tapping could overwhelm the initial build and leave a brief period without a visible response. I refined the resource management in response. During a guided family session, I helped a child discover Moon Duster and saw them repeatedly try to break the moon after succeeding. Another observation was that a typical play session for one child lasted about ten minutes.

These experiences helped me make discovery challenges more forgiving, clarify the Observatory hints and introduce a way to hide buildings that players were opening accidentally. They reinforced the importance of making Free Play enjoyable immediately, while leaving room for more deliberate patterns and exploration.

These are my qualitative observations from informal physical Android playtests. The automated performance and discovery simulations are separate engineering tests; I did not collect quantitative child-play or Android performance measurements in these sessions.

## My role and AI-assisted development

I led the creative direction, interaction design, feature priorities and approval decisions. ChatGPT assisted with planning, brainstorming, musical direction and evaluation. Codex assisted with implementation, testing, procedural artwork and audio generation, and documentation. I reviewed successive prototypes through physical playtesting and decided which refinements to keep.

Development is tracked in Git with annotated milestones covering the Special and Grand collections, Mythical Beasts, discovery rebalance and Observatory. The private project maintains editable procedural asset sources, reproducibility records, AI contribution notes and third-party licensing documentation.

**Built with** Redot 26.3 · GDScript · GPU particle shaders · Android export · offline procedural audio synthesis

This separate showcase contains documentation and optimized rendered media only. The game source, build packages, player saves and private development records remain private.

[Capture notes and media details](docs/media.md) · [GitHub profile](https://github.com/LostViking)
