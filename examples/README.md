# The last train, three ways

[← Index](../README.md) · [简体中文](README.zh-CN.md) · [Batch JSON](samples.json)

The same eight-second scene uses three kinds of input. The clerk’s line stays in Mandarin in both languages. These are original writing examples for the [482B CLI](https://github.com/SandAI-org/MAGI-2#running-inference). They have not been rendered.

## 1 · T2V

Describe the framing, visible action and sound cue in the order they happen. Give the line a speaker.

> A single locked medium shot at a small railway ticket window at dusk. Warm light pools on a brass tray. A clerk in a green cardigan slides one blue ticket under the glass. The ticket clicks against the rim. She looks up and says in Mandarin, “还赶得上。” A distant station bell answers as she withdraws her hand.

## 2 · I2V

Supply a first frame with the clerk, ticket and tray already visible. Spend the prompt on how the frame changes.

> Begin on the supplied frame. The clerk looks down and slides the blue ticket toward the camera. Keep the window frame and tray fixed as her wrist turns. A soft scrape ends in a click when the ticket reaches the tray rim. She lifts her gaze and says quietly in Mandarin, “还赶得上。” Hold on her expression as a distant bell rings.

## 3 · R2V

| Slot | Input | Job |
|---|---|---|
| `ref_1` | `clerk.png` | Face, hair and cardigan |
| `ref_2` | `window_move.mp4` | Pace and direction of camera movement |
| `ref_3` | `clerk_voice.wav` | Speaking voice, using a recording you have permission to use |

> The clerk from ref_1 wears the same green cardigan throughout. Follow the slow camera push toward the window in ref_2. At dusk she slides a blue ticket through the opening onto a brass tray. A small metallic click punctuates the movement. She looks toward the passenger, then says in Mandarin, “还赶得上。” Use ref_3 for her speaking voice. Let a distant bell ring after the line.

Use `video_path` alone for a visual clip. To also condition on its soundtrack, put `"audio_path": "assets/window_move.mp4"` in that same group. The separate voice still occupies slot 3. See the [reference schema](https://github.com/SandAI-org/MAGI-2#references).

## Try the batch

1. Complete the official setup. Copy [samples.json](samples.json) into the root of the SandAI-org/MAGI-2 checkout.
2. The JSON uses the English prompts above. Add your own files under `assets/` or change the paths. Keep just the first object inside the array for a text-only run.
3. From that checkout, run the command below. Keep the prompt enhancer off when comparing the literal text.

```bash
SAMPLES=samples.json OUTPUT_DIR=output/last_train bash scripts/run_demo.sh
```

**Review the result** at the ticket handoff and the start of the line. Check that the clerk keeps her identity, the camera stops where intended, and the bell follows the speech. Change one instruction or input at a time.
