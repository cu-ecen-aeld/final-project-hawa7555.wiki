## Video Link
See: [AI Tutor Demo](https://drive.google.com/file/d/1UWV2_x9zyKHVhO53YSV2YVO9t6lvMDfW/view?usp=drive_link)

## Project Overview
This includes Harshal's contribution to the AI-Powered Voice Tutor running on Raspberry Pi 4.

## The Video demonstrates:
- Hardware setup: Raspberry Pi 4, USB microphone, Speakers (3.5mm audio jack), LEDs, Start & Cancel buttons
- Threads intitilization, boot process, Start button usage
- Demo asking a question (recorded through mic) - "What is a Kernel module ?", "What is microcontroller and embedded systems"
- Whisper output (Speech-text), LLM streaming output, Threads working in parallel, Piper loading (Speech-Text)
- Status of LED, Green - Thinking, Red - Listening & Speaking
- Speaker outputting the answer
- Usage of cancel button (programing exiting)

## Challenges Faced

### 1. Kernel API Migration
- **Problem:** GPIO sysfs interface deprecation issue
- **Solution:** Updated driver to use modern kernel GPIO interfaces

### 2. Latency Issue
- **Problem:** 3-5 second wait for complete responses before playback
- **Solution:** Implemented LLM streaming, Text-Speech threads, Playback thread

### 3. Cross-Compilation
- **Problem:** Buildroot cross compliation output files and images
- **Solution:** Testing with nm, strings, readelf tools to verify that actual change has taken place before flashing image in SD card

### 4. Buildroot boot issue
- **Problem:** Boot sequence timing, filesystem mounting, service initialization
- **Solution:** Create custom inittab, bootconfig.txt, S00mount, S20audio

### 5. Thread Synchronization
- **Problem:** Multiple threads for audio capture, processing, and playback, so issue with synchronization and data ordering
- **Solution:** Use of pthread mutexes, condition variables, and queues

## Lessons Learned
1. **Incremental Development:** Test components individually before integration, also test user applications separate from buildroot first (Like Raspian)
2. **Edge cases in parser algo:** Whitespace handling and edge cases in text processing
3. **Driver Development:** Be as simple as you can, more compoments/functions, more failure points, more things to debug
4. **Multi threading architecture:** It actually helps for parallel processing and faster response