# Architecture and engineering notes

Boom Boom Sky uses Redot, GDScript and shader-driven particle effects. Its design goal is to make a simple touch produce an immediate and recognizable firework response, even when several fingers are touching the sky.

## Runtime structure

```mermaid
flowchart TD
    Touch[Touch input] --> Router[Per-finger input router]
    Router --> UI[Shop, Observatory and radio]
    Router --> Select[Owned firework selection]
    Select --> Rocket[Bounded rocket flight]
    Rocket --> Allocation[Explosion allocation and adaptive quality]
    Allocation --> Effect[Shader-driven firework effect]
    Allocation --> Primary[Successful primary event]
    Allocation --> Fallback[Lightweight overflow feedback]
    Primary --> Moon[Lunar reactions]
    Primary --> Discovery[Discovery evidence and patterns]
    Discovery --> Save[Versioned player profile]
    Save --> UI
    Rocket --> Audio[Bounded effect voices]
    Primary --> Audio
    Radio[Music and ambience players] --> Audio
```

The title screen uses an application session that owns the radio and discovery profile across screens, and a mode registry with stable IDs, scene references, implementation status and fixed prerequisite firework IDs. Free Play can be entered or left without reconstructing the music players. UFO Defense shares rocket travel, rendering budgets and audio playback with Free Play. Only Free Play records discoveries. The mode registry checks ownership of the original ten rewards so adding another firework later won’t move the unlock target.

## Rendering and resource management

Firework definitions describe color, emission geometry, lifetime, selection class and audio. The renderer combines procedural samples with GPU-shaded particle instances. Traditional blooms, long textured tendrils and animated creatures share the same resource-management infrastructure.

The approved limits are **24 ascending rockets, 48 concurrent explosion slots and 3,360 allocated explosion instances**. Audio has separate pooled launch, ascent and explosion voices, plus dedicated lunar and notification voices. Two music playback instances support transitions, independently of the city ambience track.

Adaptive density and lifetime-aware reclamation keep resource costs bounded. For recognizable shapes, reductions preserve important geometry and animation stages before sacrificing the visual identity. When an effect cannot be allocated, a small fallback gives immediate feedback; only a successful primary can contribute to primary-based discoveries. No gameplay cooldown is imposed in Free Play.

## Discovery and interface

Stable firework IDs identify owned rewards. Discovery logic responds to accepted launches, successful primary detonations, event timing, spatial patterns and lunar encounters. Completed evidence persists separately from unfinished gestures. The detectors consume qualifying pattern events to prevent duplicate credit.

The development process moved toward forgiving, deliberate patterns that can be produced with one finger or multitouch. Examples include successive rows, pairs that start close together and finish far apart, and a circular arrangement. The Observatory exposes the real saved evidence in separate progress indicators and reveals hints one level at a time.

Per-finger pointer capture prevents menu gestures from becoming new firework requests while other fingers remain free to play. Safe-area-aware layout supports different landscape aspect ratios. Preferences retain audio settings, class filters, discovered fireworks, revealed hints and building visibility. A hidden building also stops intercepting input.

## Verified engineering measurements

The figures below come from historical **desktop** renderer tests on Windows with Redot's Vulkan Forward Mobile renderer. They illustrate specific workloads and are deliberately separated from physical Android feedback or performance claims.

| Desktop workload | Accepted launches | Proper primary detonations |
| --- | ---: | ---: |
| v0.3.1 refined capacity, 30 cases with six varieties available | 7,014 of 8,800 taps | 7,014 of 7,014 launches |
| v0.3.1 real-time four-finger volley workload with music and ambience | 480 of 480 taps | 480 of 480 launches |
| v0.6.0 Phoenix milestone, all-unlocked Random at 250 ms intervals | 192 of 192 taps | 192 of 192 launches |
| v0.6.0 Phoenix milestone, all-unlocked Random at 100 ms intervals | 264 of 480 taps | 261 of 264 launches |

The v0.3.1 real-time desktop workload averaged 60.02 FPS, with a 30.675 ms 99th-percentile frame interval. It was a particular historical desktop workload, and demanding later creature effects have different capacity characteristics. The launch limit and fallback behavior mean the game cannot promise a full primary effect for every possible extreme input pattern.

Separately, a lightweight deterministic discovery audit ran 200 modeled fresh-profile trials across consecutive ten-minute sessions. The inputs were synthetic player profiles used to evaluate difficulty and potential discovery cascades. They were not observations of children, and the simulated frequencies are not presented as real-world discovery rates.

Physical playtests confirmed milestone behavior and led to qualitative refinements on Android. Quantitative device frame pacing, thermal behavior and memory performance were not measured in the approved playtest records.

## Provenance and version history

The project retains procedural sources for the visuals, icons, composed music and synthesized effects. The music is mastered and rendered offline into gameplay assets, and no runtime composition is required. The development repository also records creative direction, AI assistance, dependencies, license evidence and asset reproducibility.

| Annotated milestone | Focus |
| --- | --- |
| v0.1.0 | First playable sandbox |
| v0.2.0 | Lunar discovery and persistent progress |
| v0.3.0 / v0.3.1 | Midnight Radio and resource-management refinement |
| v0.4.0 / v0.5.0 | Special and Grand collections |
| v0.6.0 / v0.6.1 | Mythical Beasts and discovery rebalance |
| v0.7.0 | Observatory, progressive hints and building visibility |

The latest approved milestone is v0.7.0. The title-screen development implementation shown here is subsequent work awaiting physical review. This public-facing documentation summarizes the engineering; source, tests, private records and build materials are excluded.
