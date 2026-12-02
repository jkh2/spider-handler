# Sentinel Spider Handler

A field study of how real spiders build their webs, hunt, and repair damage, rendered live in the browser with three.js. Watch a web go up thread by thread, drop a fly into it, tear it, and watch the spider respond the way the research says her species does.

![Sentinel Spider Handler: a cross orb weaver wrapping a fly](screenshot.jpg)

**[Try the live demo →](https://jameskeithharwood.com/spider-handler/)**

Works in any modern browser on desktop or phone. For hand control, open the live demo on a device with a camera and press **Hands**.

## The five spiders

| Spider | Web | What to watch for |
| --- | --- | --- |
| Cross orb weaver, *Araneus diadematus* | Vertical orb with sticky glue droplets | Frame and spokes going up together, a temporary spiral out from the hub, the sticky spiral laid inward while the temporary one is eaten. Cut an anchor and the sector sags until she repairs the frame. Cut only capture spiral and she leaves the hole. |
| Feather-legged orb weaver, *Uloborus diversus* | Horizontal orb of dry, combed cribellate silk | No venom glands, so she wraps everything. When the fly goes quiet she crouches or shakes the web. Destroy a sector and she braces the edges first, then reweaves it "next morning". |
| Triangle weaver, *Hyptiotes cavatus* | Four-spoke triangle held taut by the spider herself | She hauls the web tight, then releases it like a slingshot. Try slow motion: she stops abruptly, but the silk keeps folding around the fly. |
| American house spider, *Parasteatoda tepidariorum* | 3D cobweb with gumfoot lines | Release a beetle on the floor. The gumfoot's sticky base catches it, the weak floor attachment peels loose, and tension hoists the beetle into the air. Later she spins a new gumfoot with her signature floor trip. |
| Grass spider, *Agelenopsis pennsylvanica* | Flat non-sticky sheet with a funnel | Speed, not glue: she dashes out with stops and heading changes, and flies can walk off or take flight before she gets there. |

## How the spider thinks

The spider is never told where the insect is, and she never scans the whole web. She knows only what her own body can feel: the vibration in the threads her feet are gripping (her feet hold real positions along each thread, not just junctions), the junctions within reach of her legs, and which thread a wave arrived on. The signal travels well along spokes and frame, loses strength crossing spiral and sheet, and is soaked up where silk meets a branch or the floor. She turns toward the leg that feels the most and steps along the thread that is shaking hardest. When the signal fades she finishes her step, then pauses, crouches, shakes or tugs (a real pull on the thread under her front leg) and keeps feeling while she waits. A break in the web really does cut her off from whatever lies beyond it, and a weak, quiet insect is genuinely easy to lose. Wind raises the background noise she has to read through.

## Controls

- **Touch / Feed / Tear** (keys 1, 2, 3): tap to pluck a thread, tap to drop an insect there, or drag across threads to cut them.
- **Touch the spider** herself and she defends: the cross orb weaver raises her front legs and flexes the web, then drops on a dragline if you persist; the feather-legged weaver shakes the web, then freezes like debris; the triangle weaver tucks in like a bud; the house spider backs off, then drops and plays dead; the grass spider bolts into her funnel. (Defensive behaviour is drawn from general knowledge of these spider groups rather than the research handoff.)
- **Hands**: with a camera on an https page, point a finger to jiggle the web (or poke the spider), make a fist and then open your hand to drop a fly, snip with two fingers like scissors to cut threads precisely, or pull two fists apart to rip the web. The camera preview floats in its own small window: drag it anywhere, use ⤢ to change its size, × to hide it (hand tracking keeps running), and **Show camera** to bring it back. It remembers where you put it. Uses MediaPipe hand tracking, the same setup as Sentinel Air Strings.
- **Views**: Natural, Silk types (each thread coloured by the silk gland it comes from), Vibration (what she feels).
- **Time**: slow motion for everything, physics included. Space bar toggles it.
- **Hide menus** (or press H): fades out every panel for a clean, documentary view, good for watching or recording clips. Everything still works while hidden; move the mouse or touch the screen to find the faint Show menus button.
- **Build speed**, **Instant web**, **Skip to next stage**, **Wind**, **Dew**, **Field guide** with sources for each species.

## About

## Credits

- **James Keith Harwood II**: creator, vision and direction, testing, and the hand-control concept.
- **Claude (Anthropic)**, partner and collaborator: design and code, including the three.js rendering, silk and dew shaders, web physics, the five species' building, hunting, repair and defence behaviours, the vibration-sensing spider brain, and hand tracking.
- **ChatGPT Astra (OpenAI)**: spider research, compiling the studies on web building, prey capture and repair that the behaviours are based on.

The field guide in the app lists the studies behind each behaviour, and labels the places where the sources were silent and the app approximates.

Single-file app: everything is in `index.html`. three.js 0.170 and MediaPipe Tasks Vision 0.10.14 load from jsDelivr.

---

Inspired by [X Post by Adam Chernick](https://x.com/ajc_builds/status/2121655458914312436?a=vnTwHl6-Jv2mtwuXY40&s=20)
