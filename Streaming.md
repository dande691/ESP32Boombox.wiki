Internet radio streaming.

### Functional overview
- Connects to an open WiFi network (chosen by user).
- Connects to an internet radio server.
- Receives HTTP events, and extracts audio data and metadata from it.
- Parses the metadata and sanitizes the result (station name, artist, song etc.)
- Send the audio data to the MP3 decoder.
- Pushes the decoded audio to I2S buffer.

### Support
- M3U and PLS playlist.
- MP3 decoding.

### Features
- Non-blocking state machine.
- Playlist parsing.
- UTF-8 text sanitization.
- ICY metadata support.
- Supports M3U and PLS playlist.
- MP3 decoding.

### Simplified working diagram
![StreamingKaavio](https://github.com/user-attachments/assets/2afff31c-b707-43c1-be53-78928021bd0a)

## Attention
The code is mostly commented, some parts are uncommented either by not doing it when I coded it (rookie mistake) or it was simple enough for me to not need a comment.
