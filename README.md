# Pomodoro Timer

A desktop timer for the [Pomodoro Technique](https://en.wikipedia.org/wiki/Pomodoro_Technique), built with Tkinter, with sound cues from pygame.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Tkinter](https://img.shields.io/badge/GUI-Tkinter-informational) ![pygame](https://img.shields.io/badge/Audio-pygame-informational)

<img src="tomato.png" alt="Tomato timer" width="120">

## Features

- Alternates 25-minute work sessions with 5-minute short breaks, and ends the cycle with a 30-minute long break.
- A countdown drawn on a tomato image, with the label changing between *Work* and *Break*.
- A different sound for work, short breaks and the long break.
- The window jumps to the front at the start of each short break so you don't miss it.
- A checkmark for every completed work session, and a Reset button to start over.

## Run it

```bash
git clone https://github.com/Amin-nekouei/PomodoroTimer.git
cd PomodoroTimer
pip install -r requirements.txt
python main.py
```

The durations are constants at the top of `main.py` (`WORK_MIN`, `SHORT_BREAK_MIN`, `LONG_BREAK_MIN`) if you want different timings.

## Author

**Amin Nekouei** · [LinkedIn](https://www.linkedin.com/in/amin-nekouei) · [GitHub](https://github.com/Amin-nekouei)
