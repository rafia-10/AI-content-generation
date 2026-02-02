 [TRP1] Rafs – AI Content Generation Challenge Submission

## 1. Environment Setup

**API Configured:**
- **Google Gemini** (free tier)
  - Used for Lyria music (instrumental)
  - No video/image generation due to free tier limitations

**Setup Steps:**
1. Clone the repo:
   ```bash
   git clone https://github.com/10xac/trp1-ai-artist.git
   cd trp1-ai-artist

    Copy and edit .env:

    cp .env.example .env

    Added:

    GEMINI_API_KEY=<your_free_gemini_key_here>

    Sync environment:

    uv sync

    Verify CLI:

    uv run ai-content --help
    uv run ai-content list-providers
    uv run ai-content list-presets

Issues Encountered & Fixes:

    CLI now requires --prompt even with presets → added descriptive prompts

    WAV file paths had to be verified before converting to video

2. Codebase Understanding

Architecture Overview:

src/ai_content/
├── providers/     # Lyria (instrumental music), Veo (video, not used), MiniMax (vocals, not used)
├── pipelines/     # Orchestrates music/video generation
├── presets/       # JSON presets for music/video styles
├── core/          # Registry, protocol, and result handling
├── config/        # .env mapping and settings
└── cli.py         # Connects CLI commands to pipelines

Insights:

    Music/video generation is provider-agnostic → pipelines handle orchestration

    Preset system allows quick generation without crafting detailed prompts

    Examples in examples/ folder provide working use cases

3. Content Generation Log

Music Tracks Generated (Free Lyria Key):
Track Name	Preset	Prompt	Duration
jazz	jazz	"Nostalgic jazz with smooth piano and soft percussion"	25s
salsa	salsa	"Fiery salsa with congas, brass, and rhythmic guitars"	30s

Video Generation:

    Used FFmpeg to convert WAVs to MP4 videos with solid-color background + text overlay:

# Jazz Track
ffmpeg -f lavfi -i color=c=blue:s=1280x720:d=30 \
-i exports/jazz.wav \
-vf "drawtext=text='Jazz Track':fontcolor=white:fontsize=48:x=(w-text_w)/2:y=(h-text_h)/2" \
-c:v libx264 -c:a aac -shortest jazz_track_video.mp4

# Salsa Track
ffmpeg -f lavfi -i color=c=red:s=1280x720:d=30 \
-i exports/salsa.wav \
-vf "drawtext=text='Salsa Track':fontcolor=white:fontsize=48:x=(w-text_w)/2:y=(h-text_h)/2" \
-c:v libx264 -c:a aac -shortest salsa_track_video.mp4

Instructions to automate video conversion:

    Save the above commands as generate_video.sh in your repo root

    Make it executable:

    chmod +x generate_video.sh

    Run it:

    ./generate_video.sh

This generates jazz_track_video.mp4 and salsa_track_video.mp4 ready for YouTube upload.

YouTube Uploads:

    Jazz Track → [Insert YouTube link here]

    Salsa Track → [Insert YouTube link here]

4. Challenges & Solutions
Challenge	Solution
CLI now requires --prompt	Added descriptive prompts for both tracks
WAV file path errors for FFmpeg	Verified correct paths (exports/)
Free-tier limitations	Used FFmpeg solid-color video + text overlay as a workaround
5. Insights & Learnings

    Lyria instrumental tracks are high-quality even with free key

    FFmpeg is a simple and effective free workaround for video generation

    Presets + prompts make music generation fast and flexible

Potential Improvements:

    Integration of free video generation provider to allow fully AI-generated video

    More built-in examples for multi-track exports


