# Final Project - Harshal Wadhwa

[Project Overview Link](https://github.com/cu-ecen-aeld/final-project-hawa7555/wiki/Project-Overview)

[Project Schedule Link](https://github.com/users/hawa7555/projects/1)


# AI Tutor

## Project Overview

For the final project, I will be creating an AI-powered tutor running on Raspberry Pi. The setup will consist of a voice input pipeline, AI language model inference system, and speech output. In one implementation, I will show local AI inference running entirely on the Raspberry Pi and also, I will show a distributed architecture where the Raspberry Pi communicates with a host machine running a larger language model via socket communication.

In order to process voice input, the system captures audio through a USB microphone and converts speech to text using Whisper.cpp, a C++ implementation of OpenAI's Whisper model. The transcribed text is then fed to a Large Language Model (LLM) running either locally using llama.cpp, or remotely on a host machine via socket communication. The LLM generates appropriate responses which are then converted back to speech using Piper TTS (Text-to-Speech) engine and output through speakers or headphones.

It has a device driver (/dev/led_status) to control GPIO-connected LEDs indicating system status (idle, processing, speaking). The application layer implements a multithreaded pipeline architecture where separate threads handle audio capture, speech recognition, LLM inference, speech synthesis, synchronized using mutexes. The Buildroot-based custom Linux image ensures minimal footprint while including all necessary audio libraries (ALSA) and AI inference frameworks.

## System Architecture Diagram
```
[User Voice Input]
       ↓
[Raspberry Pi - Custom Buildroot Linux]
  ├── Whisper.cpp (Speech Recognition)
  ├── Multithreaded Pipeline
  ├── Socket Communication → [Host LLM Server]
  ├── Piper TTS (Text-to-Speech)
  └── /dev/led_status (Custom Device Driver)
       ↓
[Audio Output + LED Status Indicators]
```

![ai-tutor-block-diagram](https://github.com/user-attachments/assets/57b165bc-737b-4e02-a6ae-67934fd8e371)

## Build System

**Buildroot** - It'll be used to deploy builds on Raspberry Pi and it's selected for faster build iterations and minimal footprint.

## Hardware Platform

My project plans to support **Raspberry Pi 4 (4GB RAM)** hardware utilizing an SD card to load a custom Buildroot Linux image. In addition to the Linux Buildroot image, we will also sideload the AI tutor application package similar to the aesd-assignments package structure. This is all based off our Assignment 5 Buildroot repository.

**Additional Hardware:**
- USB microphone for voice input
- Speaker or headphones for audio output
- GPIO LEDs for system status indication (idle, processing, speaking)

## Open Source Projects

1. **llama.cpp** - LLM inference engine
   - Link: https://github.com/ggerganov/llama.cpp
   - Purpose: AI language model inference

2. **whisper.cpp** - Speech recognition
   - Link: https://github.com/ggerganov/whisper.cpp
   - Purpose: Convert speech to text

3. **Piper TTS** - Text-to-speech synthesis
   - Link: https://github.com/rhasspy/piper
   - Purpose: Convert text responses to speech

## Previous Assignment Content

Buildroot content and assignment, socket communication, device driver, kernel modules, ioctl, Multithreading and File I/O & Process management.

## New Content

Audio processing, AI model Integration.

## Source Code Organization

**Buildroot Configuration Repository:**
- Repository: https://github.com/cu-ecen-aeld/final-project-hawa7555
- Contains: 
  - Buildroot defconfig and configuration
  - Custom package recipes
  - Root filesystem overlays
  - Build and deployment scripts

**Application Source Code Repository:**
- Repository: https://github.com/hawa7555/ai-tutor-app
- Contains:
  - Application code
  - Custom device driver source code
  - Application Makefiles/build system

**Schedule/Projects Repository:**
- Repository: https://github.com/hawa7555/final-project-assignment-hawa7555
- Contains: GitHub Projects board for sprint tracking

## Team Members

Harshal Wadhwa - Full implementation (Buildroot, drivers, application, integration)

## Schedule

[Link to Schedule Page](https://github.com/users/hawa7555/projects/1)

