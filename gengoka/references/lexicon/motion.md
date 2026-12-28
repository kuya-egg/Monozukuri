# Lexicon: motion and transitions

Seed vocabulary for movement on any screen.

## Scrolling

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| background moves slower than the front | parallax effect | |
| things appear as you scroll down | scroll reveal, scroll-triggered animation | plays once when reached |
| animation moves exactly with my scroll | scroll-linked animation, scrubbing | tied to position; runs backward too |
| section stays while its content changes | pinned section, sticky scroll | |
| story unfolds as you scroll | scrollytelling | |
| scroll lands on each section | scroll snap | |
| site takes over my scrolling | scroll hijacking | usually a complaint; name it as a risk |
| buttery, slightly delayed scroll | smooth scrolling, inertia scrolling | |
| logos sliding forever | marquee, ticker | |

## Between states and screens

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| the photo grows into the next page | shared element transition, hero animation | |
| one shape turns into another | morphing | |
| list items glide to new places | layout animation, FLIP technique | |
| one fades out as the next fades in | crossfade | |
| page changes smoothly in the browser | View Transitions API, page transition | |
| wipes across to reveal | wipe, mask reveal, clip-path reveal | |
| tiny animation when I press like | microinteraction | |

## Timing and character

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| starts fast and slows down | ease-out | suits things entering |
| starts slow and speeds up | ease-in | suits things leaving |
| feels robotic | linear easing | right for spinners and progress |
| bouncy, natural | spring animation | set by stiffness and damping, not by duration |
| goes a bit past and comes back | overshoot | |
| pulls back before it goes | anticipation | |
| items come in one after another | stagger | |
| parts keep moving after it stops | follow-through, overlapping action | |
| gently moving while waiting | idle animation, ambient motion | |
| everything timed together | choreography, orchestration | |

## Effects

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| button pulls toward the cursor | magnetic button | |
| card tilts with the mouse | 3D tilt, perspective tilt | |
| shine passes over it | shimmer, sheen | |
| letters appear one by one | typewriter effect, split-text animation | |
| scrambled letters settle into words | text scramble, decode effect | |
| line draws itself | path drawing, stroke animation | |
| dots floating around | particle system | |
| numbers count up | count-up animation, number ticker | |

## Craft

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| it stutters | jank, dropped frames | animate transform and opacity first |
| some people get dizzy | reduced motion (`prefers-reduced-motion`) | replace the motion, keep the information |
| designer's animation file in the app | Lottie, Rive | Rive adds interactive state machines |
| main poses, computer fills the rest | keyframes, tweening | |
