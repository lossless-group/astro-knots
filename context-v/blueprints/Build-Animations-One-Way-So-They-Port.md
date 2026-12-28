---
title: "Build Animations One Way, So They Port"
lede: "CSS first, then GSAP, then Lottie. Every animation has the same shape, so a good one can move to another site and take on its brand."
publish: true
status: Active
date_created: 2026-12-28
date_modified: 2026-12-28
date_authored_initial_draft: 2026-12-28
date_authored_current_draft: 2026-12-28
authors:
  - Michael Staton
augmented_with:
  - Claude Code on Claude Opus 5.6
at_semantic_version: 0.0.1.0
category: Blueprints
type: Blueprints
tags: [Animations, Motion-Design, Flare, GSAP, Lottie, CSS, Three-JS, Design-System, Portability]
site_uuid: 63d36c14-52bc-4bf7-8806-71f27854c3b2
hex_code: wufa1c
supersedes: "[[Converge-on-an-Animations-Playbook]]"
---

# Build Animations One Way, So They Port

## Why Care?

We keep seeing sites with clever animations that feel very good, and we've made some ourselves. The trouble comes later. Each site built its animations its own way, so a good one is hard to move, restyle or even compare.

Three of our sites have a gallery of animations, and in December 2026 each one handled the basics differently:

| | `dark-matter` | `banner-site` | `multiphasic-site` |
|---|---|---|---|
| Where colors come from | A set written into each 3D component for every mode | Passed in as settings | The site's theme |
| Follows light, dark and vibrant | Yes, using its own colors | Only if the page passes new ones | Yes |
| Respects a visitor's reduced motion setting | The CSS ones do, the 3D ones don't | No | Yes |

`multiphasic-site` is the closest to what this document asks for. Read its `src/components/flare/PhaseField.astro` as the example.

## Which tool

Start at the top, and move down only when the current step can't do the job.

1. **CSS.** Hovers, fades, reveals, loops, drifting gradients, simple drawing of SVG lines. No library, and it follows the theme by itself.
2. **GSAP.** When timing gets choreographed: several things in sequence, motion tied to scrolling, text that moves word by word, one shape turning into another, or anything that must pause, reverse or respond midway.
3. **Lottie.** When the animation is an illustration that someone has to draw, and drawing it in code would be worse.

**Signs that CSS has run out:** delays added up by hand to fake a sequence, JavaScript that only switches classes on a timer, or a change to one step that breaks the ones after it.

**3D and particles are a separate question.** If the picture itself needs depth, thousands of points or physics, draw it with Three.js or a canvas. GSAP can control its timing. Everything below still applies.

**Use nothing else without a reason written in the component.** A second animation library is how the approaches drift apart again.

## The shape every animation has

An animation is one component in `src/components/flare/`, named for what it shows (`WobbleRings.astro`, not `Animation3.astro`). It keeps these promises:

1. **It stands alone.** One file, plus its library if it needs one. It doesn't rely on the page's markup or on another component's styles.
2. **Colors come from the theme.** It reads semantic tokens such as `var(--color-accent)`. No hex values. This is what lets it move to another brand.
3. **The same settings have the same names:**

   | Setting | Meaning |
   |---|---|
   | `trigger` | `load`, `reveal` (scrolled into view), `scroll` (follows the scrollbar), `hover`, `click` or `none` |
   | `speed` | A multiplier. `1` is as designed, `2` is twice as fast |
   | `intensity` | A multiplier for distance and size. `1` is as designed |
   | `motion` | `auto`, or `static` for the still version |
   | `class` | Extra classes from the page |

   An animation can add its own settings, such as `ringGap`. It can't rename these.
4. **The HTML holds the finished state.** With no JavaScript, everything is visible and readable. The animation starts from somewhere else and arrives there. An animation that never runs must never hide content.
5. **Reduced motion gets a still version**, not a slower one.
6. **It cleans up and it rests.** Loops stop when they're off screen. Listeners and 3D memory are released when it's removed.
7. **Two can sit on one page.** Find elements inside the component's own root, never by a fixed `id`.
8. **It stays smooth.** Move things with `transform` and `opacity`. Avoid animating width, height, top or left.

## The score: write down why it feels good

Code says what an animation does. It rarely says why it works, and that is the part that gets lost when it moves. So each component opens with a short comment, the score:

```astro
---
/* Flare: WordRise
 * Feel:     calm and confident, like a curtain going up
 * Trigger:  reveal, once
 * Moves:    each word of the heading, up from below its line
 * Timing:   0.7s each, 0.06s apart, whole thing under 1.5s
 * Easing:   fast start, long soft landing (power3.out)
 * Detail:   the next word starts before the last one lands
 * Still:    the finished heading
 * Tool:     GSAP, because the words overlap in time
 * Source:   original, or a link to what inspired it
 */
---
```

**Detail** is the line to work hardest on. It names the one small thing that would make the animation ordinary if it were taken out. To move an animation, an agent reads the score first and the code second.

## Keep motion values in the theme

Easing and pace are part of a brand, like color. Each site's `theme.css` names a few, and animations use them:

```css
--motion-fast: 180ms;
--motion-base: 400ms;
--motion-slow: 900ms;
--motion-ease-out: cubic-bezier(0.16, 1, 0.3, 1);
--motion-ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
```

One site can then feel brisk and another calm while running the same component.

## The GSAP pattern

A sketch of the standard shape. It hasn't been run on a site yet.

```astro
<h2 class="word-rise" data-flare="word-rise" data-speed={speed} data-motion={motion}>
  {words.map((w) => <span class="word">{w}{' '}</span>)}
</h2>

<script>
  import { gsap } from 'gsap';
  import { ScrollTrigger } from 'gsap/ScrollTrigger';
  gsap.registerPlugin(ScrollTrigger);

  document.querySelectorAll<HTMLElement>('[data-flare="word-rise"]').forEach((root) => {
    if (root.dataset.motion === 'static') return;
    const speed = Number(root.dataset.speed ?? 1);

    // Scoped to this copy, and never runs for reduced motion.
    const mm = gsap.matchMedia(root);
    mm.add('(prefers-reduced-motion: no-preference)', () => {
      gsap.from('.word', {
        yPercent: 100,
        autoAlpha: 0,
        duration: 0.7 / speed,
        stagger: 0.06 / speed,
        ease: 'power3.out',
        scrollTrigger: { trigger: root, start: 'top 80%', once: true },
      });
    });
    // If the element is ever removed: mm.revert()
  });
</script>
```

- `gsap.matchMedia()` handles both reduced motion and cleanup. Calling `revert()` puts everything back as it was.
- Let CSS own the colors, so a mode switch still works. Use GSAP for movement, opacity and drawing.
- Import only the plugins the component uses.

**License.** GSAP and all its plugins are free, including for commercial work, but it isn't open source. Webflow owns it, can change the terms, and forbids using it inside a tool that lets people build animations without code in competition with Webflow. Our sites are fine. Read [the license](https://gsap.com/community/standard-license/) before putting it inside a product we sell or publish.

## The Lottie pattern

- Use the `dotlottie-web` player and the `.lottie` format, and load it only when it's near the screen.
- Ship a still image for reduced motion and for the moment before it loads.
- Its colors are baked in. Check all three modes before choosing it, or keep it to one color.
- Record where the file came from and its license in the score.

## When you see one you love on another site

1. **Save the evidence.** The link, the date, and a short screen recording, because sites change.
2. **Write the score** before any code. Slow the recording down and note what moves, in what order, for how long, and how it lands. Work out the detail.
3. **Pick the tool** from the ladder above.
4. **Build it from the score**, with our own code, shapes and brand. Learn from the idea. Don't copy the site's code or artwork.
5. **Put two or three versions in the gallery**, vary the timing and easing, and choose by feel.

## The gallery

Every animation has a page under `/design-system/flare/`, showing it in each mode with its settings and its score. That's where someone looks before building a new one. [[Flare-Components-Creative-Workflow]] covers briefs and variations.

## Moving one to another site

1. Copy the component file, and add its library to that site if it needs one.
2. Check that the site has the tokens it reads. Add any that are missing to its `theme.css`.
3. Add its gallery page.
4. Look at it in every mode, on a phone, with reduced motion on, and with JavaScript off.
5. Tune `speed` and `intensity` to the brand. Leave the code alone.

If step 5 needs code changes, fix the original so the next move is easier.

## What to do about the existing ones

Nothing needs rebuilding for its own sake. Bring an animation up to this shape the first time it's reused or changed. Start with the ones people like most.

## Checklist

- [ ] The tool is the first one on the ladder that does the job
- [ ] The score is written, including the detail
- [ ] No hex colors, and it works in light, dark and vibrant
- [ ] The standard settings use the standard names
- [ ] Content is visible with JavaScript off
- [ ] Reduced motion shows the still version
- [ ] Two copies on one page both work
- [ ] It has a gallery page

## Related

- [[Flare-Components-Creative-Workflow]]: what "flare" means, briefs, and making variations
- [[Maintain-Themes-Mode-Across-CSS-Tailwind]]: the tokens and the three modes
- [[Maintain-Design-System-and-Brandkit-Motions]]: the design system pages the gallery belongs to
- [[Maintain-a-Rigorous-Test-Suite]]: the check that catches content an animation left hidden
