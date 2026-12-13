# Video Findings Skill

**Test apps. Think out loud.**

Record your screen and say what works, where you get stuck, or what you’re
unsure about. Give the recording to your coding assistant. The skill turns
what you said into a Markdown report with screenshots and timestamps.

A skill is a set of instructions and tools that your coding assistant can run.
Video Findings works with Codex, Claude Code, and OpenCode on macOS.

[![Video Findings Skill turns a narrated screen recording into a transcript and a finding with its screenshot and timestamp](assets/video-findings-hero-v5-1280.webp)](assets/video-findings-hero-v5.png)

[Watch the demo](#from-checkout-test-to-review-report) · [Read the example report](examples/checkout/report.md) · [Install the skill](#install-with-your-ai-assistant)

Looking for the Mac app? Visit [videofindings.com](https://videofindings.com).

## From checkout test to review report

A team has updated its checkout. The reviewer tries standard delivery,
comments on two things that get in the way, and points out what works.

> “That's frustrating. I expected the next step, or a message telling me
> what to fix.”

https://github.com/user-attachments/assets/0e3e1e6f-534d-42fa-9573-5edda51d2d16

The demo follows the recording into the local transcript, shows how the skill
uses timestamps to find screenshots, and walks through all three findings in
the Markdown report. [Read the complete transcript](examples/checkout/transcript.md).
Eliza narrates and Christian voices the reviewer (both via ElevenLabs).

## What you need

- A Mac and a coding assistant that can read local files, run commands, and
  view images. Use Codex, Claude Code, or OpenCode with local access.
- Python 3.10 or later, plus FFmpeg and FFprobe for reading video and extracting
  screenshots. Your assistant can check what is already installed.
- A local screen recording in MP4 or MOV and either a local speech-to-text tool
  or a matching timestamped transcript in VTT or SRT format. If you already have
  a transcript, the skill can use it directly.

[Input formats](docs/input-formats.md) · [macOS setup](docs/setup-macos.md)

## Install with your AI assistant

Paste this into Codex, Claude Code, or OpenCode:

```text
Install the Video Findings skill for this assistant from
https://github.com/mneuschaefer/video-findings-skill/releases/latest/download/video-findings.zip
Read SKILL.md, check my local setup, and show me what is missing.
Ask before installing tools or downloading a model, then verify the setup
with the included demo.
```

The check is part of the one-time setup. It can reuse a compatible local speech
model you already have.

<details>
<summary>Install manually</summary>

Download [video-findings.zip](https://github.com/mneuschaefer/video-findings-skill/releases/latest/download/video-findings.zip).
Extract it and put the included skill folder where your assistant loads skills:

| Assistant | Skills folder |
| --- | --- |
| Codex | `~/.codex/skills/` |
| Claude Code | `~/.claude/skills/` |
| OpenCode | `~/.config/opencode/skills/` |

Follow the [macOS setup guide](docs/setup-macos.md) to check dependencies and
verify the local transcriber with the bundled demo.

</details>

## Try your first recording

1. **Record your screen with the microphone on.** Use the macOS screen recorder
   or QuickTime Player. As you test, say what you did, what happened, and what
   you expected or liked.
2. **Ask your assistant to run the skill.** Replace the example paths with your
   recording and the folder where you want the report.

   ```text
   Use the Video Findings skill on /path/to/checkout.mov.
   Save the report and its supporting files in /path/to/checkout-review.
   ```

3. **Open `Video Findings.md` and check the notes.** Each finding points to a
   moment in the recording and includes a relevant screenshot when available.
   The report links to the full transcript. Keep the report and its
   `material/` folder together so the image and transcript links work.

Share the findings your team needs. You can also ask for the report in a
specific language or request a different format, such as a ticket draft. If
an issue depends on motion, such as flicker or a drag-and-drop failure, you
can ask for a short clip of the relevant moment.

## Where the processing happens

The skill transcribes and extracts screenshots on your Mac. If your coding
assistant uses a cloud model to write the report, the text and images it receives
are handled by that provider. [Privacy notes](docs/privacy.md)

## More detail

[Output files](docs/output-artifacts.md) · [Architecture](docs/architecture.md) ·
[Motion and clips](references/temporal-evidence.md) ·
[Skill instructions](SKILL.md) · [MIT license](LICENSE)
