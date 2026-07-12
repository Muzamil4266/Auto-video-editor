🎬 Auto Video Editor
An intelligent desktop application that automatically edits videos by removing silences, dead air, and non-speech sections. Perfect for content creators, educators, and anyone who wants to polish their videos quickly.


📋 Table of Contents
What Does It Do?

Key Features

How It Works

Installation

Quick Start

Using the GUI

Configuration Options

Command Line Usage

Requirements

Tips & Tricks



What Does It Do?
Have you ever recorded a video with awkward pauses, coughing, or long silences? This tool automatically finds and removes those sections. It doesn't just look for quiet moments—it intelligently detects when there's no human speech and cuts that part out.

Unlike simple volume-based editors that might keep loud music or background noise, this tool uses advanced voice detection (WebRTC VAD) to recognize actual human speaking. Whether you're recording a podcast, tutorial, vlog, or presentation, it trims the dead air while preserving your natural speaking rhythm.

The result? A tighter, more engaging video that keeps viewers watching.




Key Features
🗣️ Smart Speech Detection
Uses WebRTC Voice Activity Detection

Ignores music, typing, and background noise

Works with any language

Customizable sensitivity levels

✂️ Intelligent Cutting
Removes silences as short as 0.45 seconds

Adds gentle padding around speech to avoid abrupt cuts

Maintains natural conversation flow

Prevents cutting mid-sentence

🎨 Visual Enhancements
Automatic scene detection for better pacing

Optional zoom-in effect ("punch-in") every few clips

Color grading presets: Cinematic, Vibrant, Noir

Maintains original quality

📱 Multiple Export Formats
YouTube - 1920×1080

TikTok - 1080×1920 vertical

Cinema - 1920×800 widescreen

Square - 1080×1080 for social media

Original - Keep source resolution

⚡ Fast Processing
Renders multiple clips in parallel

Uses hardware acceleration where available

Shows progress with a clean progress bar

🖥️ User-Friendly Interface
Dark-themed GUI with CustomTkinter

Real-time progress updates

All settings adjustable without coding

File picker for easy video selection




How It Works
The editing process happens in four main steps:

1. Audio Analysis
The tool extracts audio from your video and analyzes it frame by frame using WebRTC VAD. It identifies which parts contain human speech and which are silent or contain non-speech sounds like music or noise.

2. Scene Detection
It scans video frames to find natural scene changes (cuts or transitions). This helps ensure that when it needs to split a long clip, it does so at a visually sensible point.

3. Timeline Planning
Using the speech and scene data, it builds an optimized timeline. Long stretches of speech are split into manageable segments (max 8 seconds by default) to maintain visual interest and pacing. Tiny gaps between segments are merged for smooth playback.

4. Rendering
Each segment is rendered separately (with optional color grading and zoom effects) and then concatenated into a final video. This parallel processing makes the export much faster than traditional linear editing.


Installation
Prerequisites
Python 3.8 or higher

FFmpeg installed and added to your PATH

Install FFmpeg
Windows:

Download from ffmpeg.org

Extract and add the bin folder to your system PATH




Install Python Dependencies
bash
pip install webrtcvad-wheels customtkinter opencv-python tqdm



Quick Start
Using the GUI (Recommended)
bash
python gui.py
The graphical interface will open. Click Browse to select your video, choose an output location, adjust settings if needed, and click Start Editing.




Using the GUI
The GUI is organized into three sections:

File Selection
Input video - Click Browse to select your video

Output file - Choose where to save the edited video

Settings
Export Preset - Choose output resolution (YouTube, TikTok, etc.)

Color Style - Apply a color grade to your video

Encoder Speed - Balance speed vs. file size

Audio Bitrate - Audio quality setting

FPS Override - Leave blank to match source

Advanced Sliders
Quality (CRF) - Lower = better quality, larger file (0-51, default 18)

Min Silence Duration - How long silence must be before cutting (seconds)

Max Segment Duration - Maximum clip length before splitting

Punch-in Every - Apply zoom effect every N clips

Controls
Reset to Defaults - Restore all settings

Start Editing - Begin processing

A progress bar and status message keep you informed during editing.

Configuration Options
The config.py file contains all adjustable settings:

Setting	Description	Default
min_silence_duration	Minimum silence to cut (seconds)	0.45
silence_padding	Padding around speech (seconds)	0.12
max_segment_duration	Max clip before splitting (seconds)	8.0
min_segment_duration	Minimum clip to keep (seconds)	0.45
punch_in_every	Zoom effect frequency (every N clips)	3
crf	Video quality (lower = better)	18
parallel_render_workers	Concurrent render threads	3
keep_temp	Keep temporary render files	False




Requirements
Minimum:

8GB RAM

2+ CPU cores

1GB free disk space

Recommended:

16GB RAM

4+ CPU cores

SSD storage

Supported Formats:

MP4, MOV, AVI, MKV, WebM, M4V

Tips & Tricks
For Best Results
Good audio quality - Clear speech gives better detection

Consistent lighting - Improves scene detection

Stable frame rate - Smoother rendering

Speed Optimization
Use parallel_render_workers equal to your CPU cores

Reduce max_segment_duration for faster individual renders

Use ultrafast encoder preset for quick previews

Quality Optimization
Lower crf value (15-18) for high quality

Use medium or slow encoder preset

Keep target_preset as "original" for lossless resizing

Common Use Cases
Podcasts - Remove long pauses and breathing

Tutorials - Keep instruction clear and concise

Vlogs - Maintain viewer engagement

Presentations - Remove awkward silences



Troubleshooting
"FFmpeg not found"
Install FFmpeg and add it to your system PATH. Restart your terminal.

Video won't load
Ensure the video file isn't corrupted and is in a supported format.

Detection too aggressive
Increase min_silence_duration or decrease VAD aggressiveness in code.

Slow rendering
Reduce parallel_render_workers if your system has low RAM

Use faster encoder presets

Enable low_memory_mode in config

File size too large
Increase crf value (20-23)

Use ultrafast preset

Reduce resolution with a preset

License
This project is open-source and available under the MIT License.

Support
For issues, feature requests, or contributions, please open an issue on the repository.

Made with ❤️ for content creators everywhere























Troubleshooting

License
