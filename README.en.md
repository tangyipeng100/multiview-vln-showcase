# PureVision VLN | Multi-view Pure-Vision Language Navigation

[中文版](README.md)

This is an evolving showcase of multi-view pure-vision language navigation. The system uses visual observations and natural-language instructions to perform cross-area navigation, semantic object search, and passage through structured environments.

With a small set of scene-level demonstrations, the system can align spatial context, language goals, and continuous actions, showing practical generalization to new instructions and related environments.

## Current demos

- [Fetching fruit across floors](https://tangyipeng100.github.io/multiview-vln-showcase/#fruit-delivery): the robot takes the elevator, passes through the turnstiles and crosses the plaza to reception. A person loads the fruit and the robot brings it back to the office.
- [Outdoor route instructions and target points](https://tangyipeng100.github.io/multiview-vln-showcase/#outdoor-semantic-goal): both runs follow “Take the road on the right and stop at the target” with different targets by a hedge and alongside a building.
- Indoor cross-area navigation: living room to kitchen.
- Long-horizon tasks: leave the bedroom area, follow turns and paths through glass doors, and reach either the living-room sofa or the flower arrangement under the curved staircase. Includes the full instructions and accelerated real-robot footage.
- Long instructions and scene constraints: pass the China Mobile culture wall, select the warm-lit frameless doorway, and proceed past the elevators toward a brown leather sofa. [Watch the case](https://tangyipeng100.github.io/multiview-vln-showcase/#culture-wall-sofa)
- Long-horizon tasks over 80 m: find a yellow chair via the plant under the staircase, and reach a green-lit turnstile through two wooden doors. [Watch the cases](https://tangyipeng100.github.io/multiview-vln-showcase/#long-horizon-over-80m)
- Indoor-to-outdoor navigation: exit through the left glass door, follow the left path outside, and move toward an automatic glass door. [Watch the case](https://tangyipeng100.github.io/multiview-vln-showcase/#indoor-outdoor)
- Monocular doorway navigation: five nighttime robot runs through the main glass entrance, with three entries and two exits. [Watch the runs](https://tangyipeng100.github.io/multiview-vln-showcase/#monocular-doorway)
- Long-horizon indoor–outdoor navigation: travel from the plaza through a shaded underpass and glass doors toward an indoor reception desk, across substantial lighting changes. [Watch the case](https://tangyipeng100.github.io/multiview-vln-showcase/#underpass-indoor)
- Nighttime comparison on the same route. Top: with DAgger data, the robot enters and reaches the white reception desk. Bottom: the original model trained on daytime outdoor data does not enter. The full nighttime run with DAgger follows the comparison. [Watch the nighttime comparison](https://tangyipeng100.github.io/multiview-vln-showcase/#underpass-indoor-night)
- Few-shot indoor-to-outdoor navigation: fine-tuned on 10 collected demonstrations, with a real-robot case from indoor stairs through a turnstile and glass doors toward an outdoor manhole under strong light and changing brightness. [Watch the case](https://tangyipeng100.github.io/multiview-vln-showcase/#few-shot-indoor-outdoor)
- Few-shot outdoor-to-indoor navigation: fine-tuned on 13 demonstrations, entering through the left glass entrance toward an indoor umbrella rack. [Watch the case](https://tangyipeng100.github.io/multiview-vln-showcase/#few-shot-outdoor-indoor)
- Complex-terrain long-horizon tasks: leave the bathroom area, find a black-and-yellow traffic cone, walk onto a wooden board, and continue toward a second board, using progressively longer instructions.
- Semantic object search: bed, wooden wardrobe, and water dispenser. The water-dispenser demos include both lights-on and lights-off test scenes; training used only lights-on scene data.
- Structured passage: moving through an access gate.
- Unseen compound instruction: executing “go to the living-room area and find the long white table,” which combines cross-area navigation and semantic object search. This is one real-robot execution and is not presented as validation of all unseen instructions.
- Precise-object exploration: using the same instruction to find a small white plush toy in two scenes. The motion trend points toward the target, but close-range STOP is not yet stable; the effects of target scale and scene texture require more data.
- Elevator interaction: entering, exiting, and generating a directional trajectory according to which elevator door opens. New exit clips show strong outdoor light and mirror reflections; in one case, the red marker is completely overexposed and unrecognizable, and the robot does not reach it. The left/right selection video validates visual judgment and trajectory selection only; no movement was executed. Current real-robot results remain `10/11` successful entries and `7/10` successful exits; the new showcase clips were not used to recalculate these figures.

## Long-horizon task

[Watch the real-robot replay](https://tangyipeng100.github.io/multiview-vln-showcase/#long-horizon)

> Exit the bedroom area and turn left. Go through the glass door. Turn right and go straight, then pass through the open glass door on your right. Turn right again, keep walking straight. Go through the glass door. Stop in front of the sofa in the living room area.

> Exit the bedroom area and turn left. Go through the glass door. Turn left, and find the large flower arrangement with red anthuriums and purple orchids under the curved staircase.

> Exit the bedroom area and turn left. Go through the glass door. choose the path on your left, and find the large flower arrangement with red anthuriums and purple orchids under the curved staircase.

Indoor-to-outdoor instruction:

> Walk out of the glass door on your left, choose the path on your left, and walk to the automatic glass door.

Long-horizon instructions over 80 m:

> Turn left, walk to the green plant under the staircase and turn right, keep going straight, and find the yellow chair ahead.

> Turn right, keep going straight, pass under the staircase, continue straight, go through the wooden door, keep moving forward, pass through the second wooden door ahead, and stop in front of the green-lit turnstile.

## Simulation evaluation

Four Real2Sim evaluation replays show a model trained on real-world scene data and evaluated in InteriaGS, navigating among bedroom, bathroom, living-room, and kitchen targets. [Watch the Real2Sim cases](https://tangyipeng100.github.io/multiview-vln-showcase/#real2sim)

After the real-robot results, the page presents seven representative closed-loop simulation evaluations. They cover outdoor grass bypass/crossing, indoor cross-area navigation, precise STOP, and recovery from initial heading perturbations of ±75°. Simulation footage is clearly separated from real-robot video and includes SPL, final error, and collision counts.

These videos are closed-loop online evaluations after training, not training samples. The model continuously predicts local waypoints and STOP while the controller executes those predictions.

## Project timeline

- **2026-12-30**: Added a fruit delivery across floors and two outdoor runs combining a route instruction with a target point.
- **2026-12-18**: Added monocular robot runs entering and exiting through the main glass entrance.
- **2026-12-03**: Added a stacked comparison of nighttime entry with and without DAgger, followed by the full run with DAgger.
- **2026-12-02**: Added daytime and nighttime robot runs from an outdoor plaza through an underpass and glass doors to a white reception desk. The nighttime replay shows the robot entering and reaching the desk after training with DAgger data.
- **2026-11-24**: Added a real-robot outdoor-to-indoor navigation case targeting an umbrella rack after fine-tuning on 13 demonstrations.
- **2026-11-20**: Added a real-robot indoor-to-outdoor case after fine-tuning on 10 collected demonstrations, illustrating few-shot performance under strong light and changing brightness.
- **2026-11-11**: Added four Real2Sim indoor cross-area navigation replays, trained on real-world scene data and evaluated in InteriaGS.
- **2026-11-04**: Added a long-horizon real-robot replay past the culture wall, a warm-lit frameless doorway and elevators toward a brown leather sofa.
- **2026-10-29**: Added two real-robot long-horizon tasks over 80 m, targeting a yellow chair and a green-lit turnstile.
- **2026-10-29**: Added a long-horizon flower-search task using the left path and an indoor–outdoor navigation case through glass doors toward an automatic glass door.
- **2026-10-28**: Added three real-robot complex-terrain tasks: find a black-and-yellow traffic cone, walk onto a wooden board, and continue to the second board. [Watch the cases](https://tangyipeng100.github.io/multiview-vln-showcase/#complex-terrain)
- **2026-10-27**: Added a second long-horizon, multi-step real-robot task targeting the large flower arrangement with red anthuriums and purple orchids under the curved staircase.
- **2026-10-26**: Added a long-horizon, multi-step real-robot task from the bedroom area through successive turns and glass doors to the living-room sofa, with the full instruction in Chinese and English.
- **2026-10-12**: Added two real-robot elevator-exit clips under strong outdoor light and mirror reflections. In one, the red marker is completely overexposed and unrecognizable, and the robot fails to reach it.
- **2026-10-10**: Added a real-robot cross-area object-search case driven by an exact compound instruction absent from training, one executed elevator-entry video, and two elevator-exit clips that stop near the red lobby marker.
- **2026-10-09**: Added two cross-scene precise small-object search comparisons, elevator entry/exit statistics, and another executed elevator-entry trial.
- **2026-10-08**: Added a real-robot elevator-entry case with a limited door cue. Only a small portion of the open doorway is visible to the cameras, yet the robot still generates an entry trajectory and enters the elevator.
- **2026-09-30**: Added elevator entry, exit, and left/right door-selection scenes.
- **2026-09-29**: Published the initial real-world and simulation results, including cross-area navigation, semantic object search, access-gate passage, lighting-condition tests, and closed-loop simulation evaluation.

## Live page

GitHub Pages: `https://tangyipeng100.github.io/multiview-vln-showcase/`

New videos and scenarios will be added as the project develops.
