# Awesome AI Video Editing [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI tools for editing video you already have: cutting, clipping, captioning, dubbing, cleaning up and assembling footage.

This list is about editing, not generating video from scratch. For text-to-video and image-to-video models, see [Related Lists](#related-lists).

Every link was checked by hand in December 2026. Open-source projects are only listed if they had a commit in the past 12 months. No affiliate links, no paid placements.

## Contents

- [Online Tools](#online-tools)
  - [All-in-One Editors](#all-in-one-editors)
  - [Long Videos to Short Clips](#long-videos-to-short-clips)
  - [Cut Silences, Filler Words and Bad Takes](#cut-silences-filler-words-and-bad-takes)
  - [Captions, Subtitles and Transcripts](#captions-subtitles-and-transcripts)
  - [Translation and Dubbing](#translation-and-dubbing)
  - [Enhance Video and Audio](#enhance-video-and-audio)
  - [Script or Article to Video](#script-or-article-to-video)
  - [Video Editing APIs](#video-editing-apis)
- [Open Source](#open-source)
  - [Editors](#editors)
  - [Automatic Cutting and Clipping](#automatic-cutting-and-clipping)
  - [Transcription and Subtitles](#transcription-and-subtitles)
  - [Translation and Dubbing Pipelines](#translation-and-dubbing-pipelines)
  - [Masking, Restoration and Enhancement](#masking-restoration-and-enhancement)
  - [Video with Code](#video-with-code)
- [AI Agents, MCP Servers and Skills](#ai-agents-mcp-servers-and-skills)
- [Learn](#learn)
- [Communities](#communities)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

## Online Tools

### All-in-One Editors

- [Adobe Premiere](https://www.adobe.com/products/premiere.html) - Professional editor with text-based editing, speech enhancement and auto reframe built in.
- [CapCut](https://www.capcut.com/) - Free editor for web, desktop and mobile with auto captions, background removal and a large template library.
- [Clipchamp](https://clipchamp.com/) - Microsoft's browser editor with auto captions and text-to-speech voiceovers.
- [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) - Editing, color and audio suite whose Neural Engine handles object masking, voice isolation and speech-to-text. Most AI features need the paid Studio version.
- [Descript](https://www.descript.com/) - Edit video by editing its transcript. Deleting a sentence cuts the clip, and filler words can be removed in one pass.
- [Filmora](https://filmora.wondershare.com/) - Desktop editor for beginners with AI captions, smart cutout and audio cleanup.
- [Kapwing](https://www.kapwing.com/) - Collaborative browser editor with auto subtitles, silence removal and translation.
- [Riverside](https://riverside.fm/) - Records remote interviews in high quality, then lets you edit by transcript and pull short clips automatically.
- [Runway](https://runwayml.com/) - AI video platform best known for its generation models, with tools for editing and transforming existing footage.
- [VEED](https://www.veed.io/) - Browser editor with auto subtitles, background noise removal and eye contact correction.

### Long Videos to Short Clips

Upload a podcast, webinar or stream and get vertical clips with captions and reframing.

- [2short.ai](https://www.2short.ai/) - Turns YouTube videos into Shorts with face tracking and captions.
- [Choppity](https://www.choppity.com/) - Finds clip-worthy moments in long videos and captions them.
- [Clipping AI](https://clippingai.co/) - Paste a YouTube, Twitch, Kick or TikTok link and get short clips of the best moments with captions.
- [Eklipse](https://eklipse.gg/) - Pulls highlights out of Twitch and YouTube gaming streams.
- [Klap](https://klap.app/) - Converts long videos into TikToks, Reels and Shorts.
- [Minvo](https://www.minvo.pro/) - Clips and captions long videos for social media.
- [OpusClip](https://www.opus.pro/) - Popular clipper that scores each clip for viral potential and reframes to 9:16.
- [quso.ai](https://quso.ai/) - Long-to-short clipping plus scheduling to social channels. Formerly vidyo.ai.
- [reap](https://www.reap.video/) - Clips, captions and dubs videos, with an API for doing it in bulk.
- [Spikes Studio](https://spikes.studio/) - Clip generator for YouTube, Twitch and podcast recordings.
- [Ssemble](https://www.ssemble.com/) - Turns YouTube videos into Shorts, Reels and TikToks.
- [StreamLadder](https://www.streamladder.com/) - Converts stream highlights into vertical clips with layouts for facecam and gameplay.
- [Vizard](https://vizard.ai/) - Clipping and editing tool that also handles subtitles and translation.
- [Wisecut](https://www.wisecut.ai/) - Cuts long videos into AI-edited clips with jump cuts and background music.

### Cut Silences, Filler Words and Bad Takes

Tools for talking-head videos, podcasts and interviews. Several run as plugins inside a pro editor.

- [AutoCut](https://www.autocut.com/) - Plugin for Premiere Pro and DaVinci Resolve that removes silences, adds captions and zooms.
- [AutoPod](https://www.autopod.fm/) - Premiere Pro plugin that switches between multicam angles automatically for podcasts.
- [FireCut](https://firecut.ai/) - Plugin for Premiere Pro and DaVinci Resolve that removes silences and adds captions and zooms.
- [Gling](https://www.gling.ai/) - Made for YouTubers: removes bad takes, silences and filler words, then exports to your editor.
- [Quickture](https://www.quickture.com/) - Builds rough cuts from interview footage for professional editors.
- [Recut](https://getrecut.com/) - Desktop app that removes silent parts and exports a timeline to your editor.
- [Reduct](https://www.reduct.video/) - Transcript-based editing and footage search for teams with lots of interview recordings.
- [TimeBolt](https://timebolt.io/) - Fast local silence removal for desktop, iPhone and iPad.

### Captions, Subtitles and Transcripts

- [Captions](https://www.captions.ai/) - App for talking videos: animated captions, eye contact correction and AI edits.
- [HappyScribe](https://www.happyscribe.com/) - Transcription and subtitles in 150+ languages, with human proofreading as an option.
- [Simon Says](https://www.simonsaysai.com/) - Transcription, subtitles and translation with extensions for Premiere Pro and Final Cut Pro.
- [Sonix](https://www.sonix.ai/) - Automated transcription in 50+ languages with a browser-based editor.
- [Submagic](https://www.submagic.co/) - Animated captions, emojis and B-roll for short-form videos.
- [Trint](https://www.trint.com/) - Transcription and story-building workflow for newsrooms and media teams.
- [Zubtitle](https://www.zubtitle.com/) - Adds captions and headlines to talking videos for social media.

### Translation and Dubbing

- [BlipCut](https://www.blipcut.com/) - Video translation and voice localization at scale.
- [Dubverse](https://dubverse.ai/) - AI dubbing, subtitles and text-to-speech.
- [ElevenLabs Dubbing Studio](https://elevenlabs.io/dubbing-studio) - Dubs video into 90+ languages while keeping the original speaker's voice.
- [HeyGen](https://www.heygen.com/) - AI avatars plus video translation with voice cloning and lip sync.
- [Rask AI](https://www.rask.ai/) - Video dubbing and localization with transcript editing before export.
- [sync.](https://www.sync.so/) - Lip sync that matches mouth movement to a new audio track.
- [Vozo](https://www.vozo.ai/) - Video translation, dubbing and lip sync.

### Enhance Video and Audio

- [Adobe Enhance Speech](https://podcast.adobe.com/enhance) - Free web tool that makes speech recorded in a noisy room sound like a studio recording.
- [Auphonic](https://auphonic.com/) - Audio post-production for video and podcasts: leveling, noise reduction and loudness normalization.
- [Topaz Video](https://www.topazlabs.com/topaz-video) - Upscaling, denoising, stabilization and frame interpolation for old or low-quality footage.
- [VidTidy](https://vidtidy.cn) - Online cleanup for your own footage: AI subtitle/watermark-region removal and HD restoration, freemium with 50 free credits on signup (Chinese-language site, also offers an MCP server).

### Script or Article to Video

Assemble a video from a script, blog post or prompt using stock footage, voiceover and captions.

- [Fliki](https://fliki.ai/) - Turns scripts and articles into videos with 2,000+ AI voices.
- [invideo](https://invideo.io/) - Prompt-driven video creation with stock media, voiceover and an editor for revisions.
- [Lumen5](https://lumen5.com/) - Converts blog posts and documents into branded videos for business teams.
- [Pictory](https://pictory.ai/) - Turns scripts, articles and long recordings into short videos with stock visuals.
- [Topview](https://www.topview.ai/) - AI video agent for marketing videos and product ads.

### Video Editing APIs

- [Creatomate](https://creatomate.com/) - API and template editor for generating videos from data.
- [JSON2Video](https://json2video.com/) - Describe a video in JSON and render it through an API.
- [Shotstack](https://shotstack.io/) - Cloud video editing API with a JSON timeline format.
- [TwelveLabs](https://www.twelvelabs.io/) - Video understanding API for searching, classifying and summarizing footage.
- [VideoDB](https://www.videodb.io/) - API for indexing, searching and editing video, built for AI agents.

## Open Source

### Editors

- [Flowblade](https://github.com/jliljebl/flowblade) - Multitrack non-linear editor for Linux.
- [FreeCut](https://github.com/walterlow/freecut) - Video editor that runs entirely in the browser.
- [Kdenlive](https://github.com/KDE/kdenlive) - Full-featured editor from KDE with speech-to-text subtitles.
- [LosslessCut](https://github.com/mifi/lossless-cut) - Trims and merges video without re-encoding, so cuts are instant and quality stays intact.
- [OpenCut](https://github.com/OpenCut-app/OpenCut) - Open-source CapCut alternative.
- [OpenReel Video](https://github.com/Augani/openreel-video) - Browser-based editor with no install or upload.
- [OpenShot](https://github.com/OpenShot/openshot-qt) - Beginner-friendly editor for Linux, macOS and Windows.
- [Shotcut](https://github.com/mltframework/shotcut) - Cross-platform editor with wide format support.

### Automatic Cutting and Clipping

- [AI Youtube Shorts Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) - Turns long YouTube videos into 9:16 Shorts, using an LLM to pick the highlights.
- [auto-editor](https://github.com/WyattBlue/auto-editor) - Command-line tool that removes silent or static parts and exports to Premiere, Resolve or Final Cut.
- [AutoClip](https://github.com/zhouxiaoka/autoclip) - Local-first OpusClip alternative with an MCP server. Docs in Chinese and English.
- [AutoCut](https://github.com/mli/autocut) - Cut video by deleting lines in a transcript file, using any text editor. Docs in Chinese.
- [FunClip](https://github.com/modelscope/FunClip) - Transcribes video and lets you clip by selecting text or speakers, with optional LLM-picked highlights.
- [Gyroflow](https://github.com/gyroflow/gyroflow) - Stabilizes footage using gyroscope data recorded by the camera.
- [NarratoAI](https://github.com/linyqh/NarratoAI) - Writes a commentary script for a video, then cuts and narrates it automatically. Docs in Chinese.
- [OpenShorts](https://github.com/mutonby/openshorts) - Turns long videos into vertical shorts with moment detection, face tracking and subtitles.
- [PySceneDetect](https://github.com/Breakthrough/PySceneDetect) - Detects scene cuts and splits video into scenes.

### Transcription and Subtitles

- [AutoSubs](https://github.com/tmoroney/auto-subs) - On-device subtitles that connect directly to DaVinci Resolve, Premiere and After Effects.
- [Buzz](https://github.com/chidiwilliams/buzz) - Desktop app that transcribes and translates audio offline with Whisper.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - Faster reimplementation of Whisper using CTranslate2.
- [ffsubsync](https://github.com/smacke/ffsubsync) - Automatically syncs a subtitle file to its video.
- [Subtitle Edit](https://github.com/SubtitleEdit/subtitleedit) - Subtitle editor with speech recognition, translation and timing tools.
- [VideoCaptioner](https://github.com/WEIFENG2333/VideoCaptioner) - LLM-assisted subtitle generation, line breaking, correction and translation.
- [Whisper](https://github.com/openai/whisper) - OpenAI's speech recognition model behind many of the tools on this list.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Whisper ported to C/C++ for fast local transcription, including on laptops and phones.
- [WhisperX](https://github.com/m-bain/whisperX) - Whisper with word-level timestamps and speaker labels.

### Translation and Dubbing Pipelines

- [OpenCreator](https://github.com/krillinai/OpenCreator) - Video translation and dubbing for 120+ languages. Formerly KrillinAI.
- [pyvideotrans](https://github.com/jianchang512/pyvideotrans) - Translates a video and embeds dubbed audio and subtitles.
- [VideoLingo](https://github.com/Huanshere/VideoLingo) - Subtitle cutting, translation, alignment and dubbing aimed at Netflix-level subtitles.

### Masking, Restoration and Enhancement

- [Demucs](https://github.com/adefossez/demucs) - Separates vocals, drums, bass and other stems from a soundtrack.
- [ProPainter](https://github.com/sczhou/ProPainter) - Video inpainting for removing objects and filling in the background.
- [python-audio-separator](https://github.com/nomadkaraoke/python-audio-separator) - Command-line stem separation to split dialogue from music.
- [SAM 2](https://github.com/facebookresearch/sam2) - Meta's Segment Anything model for tracking and masking objects across video frames.
- [Video2X](https://github.com/k4yt3x/video2x) - Machine-learning upscaling and frame interpolation for video.

### Video with Code

- [FFmpeg](https://github.com/FFmpeg/FFmpeg) - The command-line foundation for cutting, converting and filtering video. Most tools here use it under the hood.
- [Manim](https://github.com/ManimCommunity/manim) - Python framework for explanatory animations, maintained by the community.
- [Mediabunny](https://github.com/Vanilagy/mediabunny) - TypeScript toolkit for reading, writing and converting video in the browser.
- [Motion Canvas](https://github.com/motion-canvas/motion-canvas) - Create animated videos with TypeScript and a live preview editor.
- [MoviePy](https://github.com/Zulko/moviepy) - Python library for cutting, compositing and titling video.
- [Remotion](https://github.com/remotion-dev/remotion) - Make videos with React components and render them on a server.
- [Revideo](https://github.com/midrender/revideo) - Create videos with code, with an API for rendering at scale.

## AI Agents, MCP Servers and Skills

Let a coding agent such as Claude Code or Codex do the editing. Most of these projects are less than two years old, so expect rough edges.

- [CutVoke](https://github.com/frankShan001/CutVoke) - Local-first desktop editor with a built-in MCP server, so AI agents and people edit the same multitrack timeline. Still in preview.
- [DaVinci Resolve MCP](https://github.com/samuelgursky/davinci-resolve-mcp) - MCP server that lets an AI assistant control DaVinci Resolve Studio.
- [Diffusion Studio Editor](https://github.com/diffusionstudio/editor) - Video editor designed to be driven by agents.
- [Director](https://github.com/video-db/Director) - Framework for building video agents on top of VideoDB.
- [FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline) - Editing agent that turns a stated intention into an edit.
- [HyperFrames](https://github.com/heygen-com/hyperframes) - HeyGen's open-source editor for editing your own footage with Claude Code, Codex and other agents.
- [OpenChatCut](https://github.com/0xsline/OpenChatCut) - Conversational editor with a multitrack timeline, Agent Skills and MCP.
- [Pireel](https://github.com/pireel/pireel) - Captions, cuts and B-roll, exportable to Premiere and DaVinci, controllable over MCP.
- [Remotion Agent Skills](https://github.com/remotion-dev/skills) - Official skills that teach coding agents how to build Remotion videos.
- [video-use](https://github.com/browser-use/video-use) - Edit videos with coding agents, from the team behind browser-use.
- [VideoAgent](https://github.com/HKUDS/VideoAgent) - Research framework for agent-based video understanding, editing and remaking.

## Learn

- [DaVinci Resolve Training](https://www.blackmagicdesign.com/products/davinciresolve/training) - Free official courses and books covering editing, color and audio.
- [FFmpeg Documentation](https://ffmpeg.org/documentation.html) - Reference for every command and filter.
- [Frame.io Insider](https://blog.frame.io/) - Practical articles on post-production workflows.
- [Model Context Protocol](https://modelcontextprotocol.io/) - What MCP is and how AI assistants connect to tools such as editors.
- [No Film School](https://nofilmschool.com/) - News, gear and editing techniques for filmmakers.
- [PremiumBeat Blog](https://www.premiumbeat.com/blog/) - Tutorials on editing, sound and motion graphics.
- [Remotion Docs](https://www.remotion.dev/docs/) - Getting started with programmatic video in React.
- YouTube channels:
  - [Cinecom.net](https://www.youtube.com/@CinecomNet) - Editing and VFX tutorials for Premiere Pro and After Effects.
  - [Justin Odisho](https://www.youtube.com/@JustinOdisho) - Short tutorials on Premiere Pro, After Effects and editing tricks.
  - [Premiere Gal](https://www.youtube.com/@PremiereGal) - Premiere Pro and creator workflow tutorials.

## Communities

- [Creative COW](https://creativecow.net/) - Long-running forum for video professionals.
- [r/davinciresolve](https://www.reddit.com/r/davinciresolve/) - DaVinci Resolve help and showcases.
- [r/editors](https://www.reddit.com/r/editors/) - Community for professional editors.
- [r/premiere](https://www.reddit.com/r/premiere/) - Premiere Pro help and tips.
- [r/VideoEditing](https://www.reddit.com/r/VideoEditing/) - General editing questions at every level.
- [Remotion Discord](https://discord.gg/remotion) - Help with programmatic video.

## Related Lists

- [Awesome DaVinci Resolve](https://github.com/Greenysmac/awesome-davinci-resolve) - Plugins, tools and resources for DaVinci Resolve.
- [Awesome FFmpeg](https://github.com/transitive-bullshit/awesome-ffmpeg) - FFmpeg tools and resources.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - MCP servers of every kind.
- [Awesome Video](https://github.com/krzemienski/awesome-video) - Streaming video tools, players and encoding.
- [Awesome Video Diffusion](https://github.com/showlab/Awesome-Video-Diffusion) - Research on video generation models.

## Contributing

Suggestions are welcome. Read the [contribution guidelines](contributing.md) first.
