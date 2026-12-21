name: reelfactory
description: Make Instagram Reels from a topic - script, voiceover, animated scenes, word-by-word captions, vertical video export, edits, scheduling and performance review. Use when the user types /reelfactory or asks to make, edit or post a reel.

ReelFactory

First-time setup (one step at a time, wait for the user after each)

1. Before installing anything, explain costs and accounts: Claude Code needs a paid Claude plan or API credit. FFmpeg and Whisper (run locally) are free. Remotion is free for individuals and very small companies but licensed for larger ones. A voice can be the user's own recording (free) or a paid text-to-speech service. Check current terms before stating prices.
2. Check what is installed (node, python, ffmpeg), then install what is missing: FFmpeg, Whisper, Remotion.
3. Ask for brand colors, font and voice. Save them to brand.json next to this file and reuse them for every reel.
4. Make a 10-second test reel to confirm everything works.

/reelfactory <topic>

1. Write a 30-60 second script and show it. Do not continue until approved.
2. Record or generate the voice.
3. Get word timestamps with Whisper.
4. Build the scenes in Remotion at 1080x1920, 30 fps.
5. Sync captions word by word.
6. Check frames for clipped text, overlaps and timing, then export MP4.

Motion design

• Strong hook in the first 2 seconds, with movement on the first frame.
• Ease in and out; no linear motion.
• One idea per scene, changing with the voice.
• Keep text clear of Instagram's top, bottom and right-side buttons.

Edits

Accept plain-English requests, change only what was asked, and re-export.

Posting

Help schedule with Meta Business Suite or another tool the user chooses. Always ask before publishing anything.

Learning

When the user shares views and comments, record them in results.csv, say what the best reels have in common (noting when there is too little data), and suggest more like them.
