# Camera Layout Kit

Block your shot on a 3D stage with your fingers, then let Claude turn the exact camera angle, lens and character placement into an image prompt. Describing "slightly above, from behind on the left, wide-angle" in words is where image models most often go wrong. This kit replaces guessing with measured values, so you burn fewer credits on retries.

## Why use it

- **Set the angle by touch, not by description.** Drag to orbit the camera, pinch to move closer, and slide the lens bar from ultra-wide to telephoto. You see the shot before you spend a single credit.
- **The numbers come from the stage, not from guesses.** The tool works out where each character lands in the frame, how big they appear, and which side of them faces the camera. Claude copies those values into the prompt unchanged.
- **Multiple characters stay in place.** Each person gets their own position, body direction, head turn and action note, so left and right don't swap and two bodies don't merge into one.
- **No more faces on the back of a head.** The pose rules strip face and expression words from anyone seen from behind and describe hair and clothing instead, which fixes the most common pose error in AI images.
- **Hands and proportions are planned up front.** Each visible hand gets one named hand shape, and each character gets a proportion card (head count, build, hand size) matched to the art style, so the same person looks consistent across images.
- **Built for phones.** One-finger orbit, two-finger pan and zoom, and large touch targets. Every control works on a phone screen.
- **Cheaper generations.** Claude compares a few models, picks the cheapest one that draws people well, shows you the expected credit cost, and makes one sample before doing the full set.
- **A clear fix for each kind of miss.** If the result doesn't match the stage (wrong height, no wide-angle feel, swapped sides), there is a specific fix for each symptom.

## What's inside

| Skill | What it does |
|---|---|
| `camera-layout-prompt` | Opens the 3D layout stage and turns a saved layout into a prompt, then generates with an affordable model |
| `higgsfield-pose-prompt` | Pose and proportion rules: body map, joint limits, hand shapes, visible-side rules and a pre-generation checklist |

The stage itself is a web page hosted at https://mcred1594-tech.github.io/camera-layout-stage/ (source: [camera-layout-stage](https://github.com/mcred1594-tech/camera-layout-stage)).

## Install

- **Claude apps:** find "Camera Layout Kit" in the plugin directory and add it.
- **Claude Code:**

  ```
  /plugin install camera-layout-kit --marketplace mcred1594-tech/camera-layout-kit
  ```

## How to use

1. Say "camera angle", "shot layout" or "구도 잡기". Claude opens the stage as a page.
2. Place characters, set the camera and lens, and add a short action note for each person.
3. Press **Save → Prompt**, add your background, art style and character looks, then copy the combined text into the chat.
4. Claude refines the poses, shows the model, expected credits and the final prompt, and generates one sample first.

## Requirements

- Claude with skills enabled (Claude apps or Claude Code).
- The Higgsfield connector is needed for generating images directly. Without it, you can still use the stage and copy the prompt into any image tool.

## Notes

- The stage interface and skill instructions are currently written in Korean. Prompts are produced in English.
- License: MIT
