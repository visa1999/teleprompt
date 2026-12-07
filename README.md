# Teleprompt

[**Try the live demo →**](https://visa1999.github.io/teleprompt/?demo=1)

**Problem:** Reading notes while rehearsing or recording makes it easy to lose your place.

**What I built:** A browser teleprompter with a script editor, adjustable auto-scroll, mirror and full-screen modes, and a reading guide. I built the original prototype as a Claude Artifact. This standalone version uses HTML, CSS, and vanilla JavaScript.

**Try it:** Open the demo to load a sample script, then click **Start**. For your own text, open **Scripts** and choose **+ New script**. You can also download this repo and open `index.html` directly.

## Prompter preview

![Live Teleprompt prompter showing the sample script, reading guide, and playback controls](https://github.com/user-attachments/assets/0f570c5e-5d3c-451f-a43d-eeb1c0628a2e)

## Prompter controls

| Control | Action |
| --- | --- |
| Space | Start or pause |
| Up / Down | Adjust scrolling speed |
| + / − | Adjust text size |
| Page Up / Page Down | Move through the script |
| Mouse wheel or drag | Move manually |

The prompter also includes an adjustable text width, mirror mode, a countdown, and fullscreen where the browser supports it. Scripts and settings are saved in the same browser.

## Standalone vs. Claude Artifact

Microphone dictation, AI replies, meeting summaries, and cloud saving are part of the original Claude Artifact. They are not available in this standalone demo.

Use microphone and AI features only where recording and AI assistance are permitted. Avoid entering sensitive scripts, CVs, or meeting notes on shared computers.
