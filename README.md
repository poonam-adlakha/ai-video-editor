# AI Video Editor skill for Claude and ChatGPT

Turn a raw talking-head clip into an edited reel with captions, text behind you, camera angles, glass cards and charts. No prompt writing: upload your video, call the skill, pick a style.

## Download

**[Download ai-video-editor.zip](ai-video-editor.zip?raw=1)**

## Set it up in Claude

1. Turn on code execution: **Settings** › **Capabilities** › **Code execution and file creation** (newer layout: **Create and edit files**).
2. Add the skill: **Plugins** in the sidebar › **Add** › **Upload plugin** › pick `ai-video-editor.zip`.
   Older layout: **Customize** › **Skills** › **+** › **Create skill** › **Upload a skill**.
3. Start a new chat, attach your video, and send: `Edit my video with ai-video-editor`
4. Reply with a style number: **1** Cinematic, **2** Editorial, **3** Bold, **4** Clean.
5. Download your edited MP4.

## Set it up in ChatGPT

Skills in ChatGPT are listed for Business, Enterprise, Edu and Healthcare workspaces. On Plus or Pro, look for Skills in the ChatGPT desktop app.

1. Add the skill: **Plugins** in the sidebar › **Skills** tab › **Add** › **Upload from your computer** › pick `ai-video-editor.zip`. Wait for the scan to finish.
2. Start a new chat and attach your video.
3. Type `@`, pick **ai-video-editor**, and send: `edit my video`
4. Reply with a style number (1 to 4).
5. Download your edited MP4.

**No Skills section?** Attach `ai-video-editor.zip` and your video in the same chat and send:
`Unzip this skill and follow its SKILL.md to edit my video.`

## Tips

- Paste the words you say in the video for perfect captions (optional).
- Several clips are fine: attach them in order, the skill joins them.
- Your audio and video shape stay as recorded.

## Credits

Fonts are open source (SIL OFL). The person cut-out uses the open Robust Video Matting model (GPL-3.0). See `assets/NOTICE.txt` inside the zip.
