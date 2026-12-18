# RigPilot — motion retargeting in Blender

> **Source code coming soon** — This repository currently contains documentation only. RigPilot runs locally. I’m preparing the Python toolkit, MCP server and setup instructions for release here.

I wanted to give a local language model two things, a motion capture file and a rigged character, and have it help me transfer the performance between skeletons. The result is a Python toolkit with a local Model Context Protocol (MCP) server and a review step before the motion is applied.

![Two synthetic skeletons of different proportions perform a squat and overhead reach](assets/proportions.gif)

*Illustration using original procedural motion. Watch how the knees and wrists travel when limb lengths change. The animation explains the retargeting problem. The recorded RigPilot checks are below.*

## Where the motion comes from

I use RGBMocap to obtain motion data from reference video. I supply the motion FBX and target character to the local model. The retargeting library starts with those assets.

![Left arm mapping from a saved run. LeftForeArm maps to Left_Elbow before baking.](assets/bone-map.png)

## What the model does

I use OpenCode with llama.cpp for local inference. The local model calls the tools and adjusts rig-specific JSON settings. The controller inspects the assets and proposes which source bones correspond to target bones. I can review uncertain matches and request corrections before approving the transfer.

The Blender scripts apply the mapping and bake the animation. Preview and validation tools help me inspect the result before export. A mapping that works for one skeleton still needs checking on another.

## What I checked

![Three rigs passed the standalone motion check on each of three clips spanning 451, 1,107 and 726 frames](assets/checks.svg)

[Download the nine verification results (CSV)](assets/checks.csv)

![Left and right foot contact intervals across three rigs, with drift warnings highlighted](assets/contacts.png)

For the same motion clip, the checks flagged 17 of 34 candidate intervals on the first rig, 20 on the second and 17 on the third. I use the flags to decide where to inspect the animation. An intentional pivot can also move the ankle during contact.

| Area | What the saved runs show |
| --- | --- |
| Motion editing | A 555-frame export includes mirroring, timing changes and layered edits. The run checks scripted operations, not how reliably a model interprets free-form instructions. |
| Foot contact | The edit report records contact corrections. I haven’t measured the reduction in visible foot sliding across rigs. |
| Hands and props | Separate examples cover finger transfer, hand posing and picking up, carrying and releasing a prop. |
| Facial animation | In one 451-frame example, 158 frames had tracked measurements and 293 held the previous value. Some expressions had no corresponding target. |
| Rig repairs | Repair tools and comparison runs exist. I still review the output for each rig. |

## Refining the input

I’m separately investigating how additional video analysis models could improve the motion before retargeting. I want to compare the same movement on the same rig, looking for changes in foot sliding, jitter and pose accuracy. I have no measured improvement to report yet.

## Development approach

I designed the workflow and used ChatGPT to help write the Python scripts. The local language model has a different role during a transfer. It operates the tools on the supplied motion and character.
