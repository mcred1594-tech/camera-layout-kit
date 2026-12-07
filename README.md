# Camera Layout Kit

**Get the exact camera angle you want from any AI image tool.** Block your shot on a free 3D stage with your fingers, press **Save → Prompt**, and paste the result into Midjourney, ChatGPT, Gemini, Higgsfield or any other image generator. No install needed for the stage: [open it here](https://mcred1594-tech.github.io/camera-layout-stage/) (English and Korean).

With the Claude plugin, Claude also fills in poses, hands and proportions, stops faces from appearing on the back of a head, and picks a cheap model to draw one sample first.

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
- Works with any image tool: copy the combined prompt from the stage. The Higgsfield connector is only needed if you want Claude to generate the images for you.

## Notes

- The stage works in English and Korean (switch with the button at the bottom). Prompts are always produced in English.
- License: MIT
