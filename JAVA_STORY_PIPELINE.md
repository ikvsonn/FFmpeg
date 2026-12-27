# Java Story Pipeline — FFmpeg Integration

The JavaFX story renderer uses the FFmpeg command-line executable to encode its numbered PNG frames, add narration audio, burn in the generated SRT subtitles, and write `final_story.mp4`.

Required FFmpeg capabilities:
- H.264 `libx264` encoder
- `subtitles` video filter (libass enabled)
- AAC audio encoder

Run the Java application with an explicit executable path when FFmpeg is not on PATH:

```bash
mvn javafx:run -Djavafx.args="--audio narration.wav --model models/ggml-base.en.bin --ffmpeg /path/to/ffmpeg"
```

The Java source invokes FFmpeg with `ProcessBuilder`; it does not use Python bindings. This repository is the FFmpeg source mirror, not a prebuilt Windows executable.

Main Java project: [ikvsonn/blender](https://github.com/ikvsonn/blender) (see `pom.xml`, `src/main/java/com/story/MainAnimator.java`, and `README.md`).
