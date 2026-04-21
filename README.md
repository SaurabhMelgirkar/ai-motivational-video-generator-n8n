# AI Motivational Video Generator (n8n)

This repository contains an automated n8n workflow for generating short AI motivational videos using text-to-speech and FFMPEG.

## Overview

The workflow manually triggers an execution, automatically converts a supplied quote text to speech using the free Google Translate API, and uses FFmpeg to wrap the audio together with a static background image (`bg.jpg`) to generate a motivational video (`output.mp4`).

### Workflow Steps:

1. **Manual Trigger**: Starts the n8n execution.
2. **Set Quote**: Defines the motivational text (via JavaScript node).
3. **Text-to-Speech**: Queries the free Google Translate TTS API to generate voice audio without any API key requirements.
4. **Save Audio**: Saves the retrieved TTS output to `voice.mp3`.
5. **Generate Video**: Executes an FFmpeg shell command to create `output.mp4` by combining the default background image and the synthesized voice audio.

## Prerequisites

- **n8n**: For importing and running the `workflow2.json` automation flow.
- **FFmpeg**: Must be installed on your system or the environment running n8n to process the generated video.

## Get Started

1. Import `workflow2.json` into your n8n workspace.
2. Ensure you have Node dependencies / environments properly configured for execution.
3. Update the file paths in the "Save Audio" and "Generate Video" nodes to correctly point at the folder where you store your `bg.jpg`.
4. Trigger the workflow manually and find your completed video (`output.mp4`) at the specified path.
