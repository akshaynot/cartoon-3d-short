# Cartoon 3D Short

Create vertical stories with inked 2D characters, a painted Three.js town and synchronized sound. The included BridgeShort example runs for 67.5 seconds at 30 fps. Its 15 shots demonstrate camera movement, a collapsing bridge, lighting changes and an illustrated explanation.

## Use with Codex

Clone this repository into a fresh folder. For a personal installation, place the complete folder under ~/.codex/skills/cartoon-3d-short. Back up an existing installation first. Work on a separate copy for each story.

> Use $cartoon-3d-short to plan a 30-second Hindi short about why a swing goes higher. Show the storyboard before rendering.

See [the workflow](SKILL.md) and [example narration](references/example.md). The starter is editable source. Changing the script alone will leave the example animation in place.

## Preview

Use Node 24, npm and Python 3.12. For audio and video review install FFmpeg and ffprobe on PATH. Run these commands from the project root with a Python virtual environment activated.

~~~sh
npm ci
python -m pip install -r requirements.txt
npm test
npm run stills -- out/frame_ 30,150 0.5
npm run studio
~~~

The offline test checks Python syntax, timeline coverage, frame rate, prop headers and the stills script. Remotion may download a browser on first use. Set CHROME_PATH for stills or pass --browser-executable to the render command for an existing Chrome installation. REMOTION_TMP selects a temporary directory for stills. COMPOSITION selects a different composition for stills.

## Narration and export

Create voice/narration.txt with just the spoken words. On Windows run the following with a matching installed voice.

~~~powershell
powershell.exe -NoProfile -File scripts/narrate.ps1
~~~

Alternatively provide 48 kHz PCM voice/voice.wav and voice/words.json with word times in seconds, for example [{"w":"Hello","s":0.1,"e":0.5}]. Check pronunciation and pauses. No voice recording is distributed.

After storyboard approval, align the picture and audio timelines. Start a fresh audio/_cache after score or effects edits. The following commands target the bridge example and export 1440 × 2560.

~~~sh
npm test
npm run mix
npm run video -- BridgeShort out/video.mp4 --crf=16
ffmpeg -n -i out/video.mp4 -i audio/mix.wav -map 0:v:0 -map 1:a:0 -c:v copy -c:a aac -b:a 256k -movflags +faststart out/final.mp4
python scripts/short_qa.py out/final.mp4 out/qa out/bridge/shots.json
~~~

Inspect out/qa/report.md and the contact sheets. Check loudness and listen to the final file. The shot extractor expects the example story.ts formatting. Adjust it when changing the timeline structure.

## Credits

Adapted from [Mr omi’s animated shorts](https://github.com/mromidev/claude-animated-shorts) at e3b817b6afc6cd413466d43f11ba31209e034bbf. Code and documentation retain the [MIT license](LICENSE). Kenney props include their CC0 notices under public/bridge/kenney. Dependencies retain their respective licenses. Private reference frames, contact sheets and recordings are excluded.
