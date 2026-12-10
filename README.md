
# CueSense

CueSense is a senior project prototype that uses automatic speech recognition (ASR) and text matching to identify predefined lines of dialogue and trigger simulated theatrical cues

The project consists of two components:

- A controlled evaluation comparing exact and fuzzy matching using prerecorded audio
- A separate demo that uses mic input to detect and trigger theatrical cues

## Predefined Cues

| Cue ID | Cue Line | Action |
|---|---|---|
| C01 | Wait, I think I heard something just now. | FOOTSTEPS |
| C02 | There's no turning back now. | CURTAIN CLOSE |
| C03 | Something strange is going on up there. | LIGHTS PURPLE |

If no valid cue is detected, the program returns `NONE`.

## 1. Experimental Evaluation

### How It Works

1. The program loads prerecorded WAV audio files
2. Faster-whisper transcribes the speech into text
3. The transcript is converted to lowercase and stripped of punctuation. Whitespace is also standardized
4. Exact and fuzzy matching are applied to the same normalized transcript
5. The program displays the results and saves them to a CSV log

Exact matching requires an identical normalized cue line.

Fuzzy matching uses RapidFuzz with a similarity threshold of 90 and rejects tied or below threshold matches.

### Requirements

- Python 3.12
- faster-whisper 1.2.1
- RapidFuzz 3.14.6
- Prerecorded WAV files
- Dependencies listed in `requirements.txt`

### Setup and Run

Open PowerShell and navigate to the root CueSense project folder.

Create a virtual environment:

```powershell
python -m venv .venv
```

Install the required dependencies:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Run the evaluation program:

```powershell
.\.venv\Scripts\python.exe cuesense.py
```

Select the development or test dataset when prompted.

Note: Running the evaluation again may overwrite existing CSV logs. Preserve the original evaluation results before rerunning the program.

### Evaluation Results

The final evaluation used 12 separate test recordings consisting of 6 cue recordings and 6 non-cue recordings.

- Both matching methods correctly classified all 12 recordings
- Neither method produced false positives or false negatives
- Both methods achieved 100% precision, recall, and F1-score
- Median offline processing time was 0.562 seconds

These results are limited to a small dataset recorded by one speaker under relatively clean recording conditions.

The frozen experimental version is preserved in [commit 19277ef](https://github.com/asagu383/CueSense/commit/19277efa6d6358084dc788640ac7183e7c01062a).

The subsequent microphone and sound playback demonstration was developed separately and does not form part of the original experimental evaluation.

## 2. Microphone and Sound Playback Demonstration

Updated: December 2, 2026

The demo extends CueSense by introducing mic input as an alternative to prerecorded audio. Sound effects can then be triggered based on the detected cue. Currently, only C01 has a sound effect mapped to it.

This demo is separate from the original experimental evaluation. The original evaluation remains unchanged including its implementation and supporting files.

### How It Works

1. The user manually starts a 6 second microphone recording
2. The recording is saved as a WAV file
3. Faster-whisper transcribes the recorded speech
4. Fuzzy matching identifies the cue using a threshold of 90
5. If the detected cue has an associated sound effect, the sound plays once

Rejected or unmapped cue decisions remain silent.

### Demo Setup

The demo uses a separate virtual environment to avoid modifying the original evaluation environment

From the root CueSense project folder, navigate to the demo folder:

```powershell
cd demo
```

Create the demo virtual environment:

```powershell
python -m venv .venv-demo
```

Install the demonstration dependencies:

```powershell
.\.venv-demo\Scripts\python.exe -m pip install -r requirements-demo.txt
```

The additional demonstration dependencies include:

- sounddevice 0.5.3
- soundfile 0.13.1

A Windows computer, microphone, and audio output device are required.

#### Sound Effect Setup

To obtain the footsteps WAV sound effect:

1. Download [Footsteps on Wood by DRAGON-STUDIO](https://pixabay.com/sound-effects/film-special-effects-footsteps-on-wood-397989/) from Pixabay
2. Convert the downloaded audio to WAV format if necessary
3. Create a `sounds` folder inside the `demo` folder if it doesn't already exist
4. Save the WAV file as `footsteps.wav` inside the `sounds` folder

The resulting file path should be `demo/sounds/footsteps.wav`

### Run the Microphone Demo

From the demo folder, run:

```powershell
.\.venv-demo\Scripts\python.exe demo_cuesense.py
```

Press Enter when prompted to start recording.

Example cue phrase:

> Wait, I think I heard something just now.

Expected result: C01 is detected and the footsteps sound plays once.

Example non-cue phrase:

> I think we should go home now.

Expected result: NONE is returned and no sound plays.

Enter `y` to record another phrase or `n` to end the demonstration.

### Run the Prerecorded Audio Demo

The demonstration also supports existing WAV recordings as a fallback.

From the demo folder, run:

```powershell
.\.venv-demo\Scripts\python.exe demo_cuesense.py ..\cue01.wav
```

### Demonstration Results

On December 2, 2026, 4 microphone trials and 1 prerecorded fallback trial were completed.

- Both microphone cue trials correctly detected C01 and played the footsteps sound once
- Both microphone non-cue trials correctly returned NONE and remained silent
- The prerecorded fallback successfully detected C01 and played the sound

The demonstration results are documented in `demo_log.csv`.

These trials are functional demonstration checks and are not part of the original experimental evaluation.

### Demonstration Limitations

- Recording must be manually initiated
- Speech is processed after recording finishes
- Continuous microphone listening is not implemented
- Currently, only C01 has an audible sound effect
- The prototype doesn't control actual theatre equipment

## Project Files

### Main Project

- `cuesense.py` - Main experimental evaluation program
- `requirements.txt` - Evaluation dependencies
- `clip_labels.csv` - Recording labels and dataset assignments
- `development_log.csv` - Development results
- `development_comparison.csv` - Development threshold comparison results
- `test_log.csv` - Final evaluation results
- `cue_matcher.py` and `transcribe_audio.py` - Earlier implementations retained for development history
- WAV files - Development and test recordings

### Demo Folder

- `demo_cuesense.py` - Mic and prerecorded audio demo
- `demo_helpers.py` - Mic recording and sound playback helpers
- `README_demo_helpers.md` - Documentation for the supplied helpers
- `requirements-demo.txt` - Demo dependencies
- `demo_environment.txt` - Installed demo package versions
- `demo_log.csv` - Demo trial results
- `demo_recordings/` - Locally generated mic recordings (not included in the repository)
- `sounds/` - Locally stored sound effects (see Sound Effect Setup)

## Sound Attribution

- Sound effect: [Footsteps on Wood](https://pixabay.com/sound-effects/film-special-effects-footsteps-on-wood-397989/)
- Creator: DRAGON-STUDIO
- Source: Pixabay
- License: [Pixabay Content License](https://pixabay.com/service/license-summary/)

The sound effect is used for C01 in the CueSense demonstration.

## Acknowledgements

Thank you to my project supervisor, Jordan Kidney, for his guidance and feedback throughout the development of CueSense.

The microphone recording and sound playback helper functions (`demo_helpers.py`) and their accompanying documentation were provided by Jordan and integrated into the existing CueSense implementation.