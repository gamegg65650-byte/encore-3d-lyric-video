# Encore

An animated lyric video for Rihanna’s **Don’t Stop the Music**. A 3D dancer shares the frame with the lyrics. During instrumental breaks, two more dancers take the place of the text.

<p align="center">
  <a href="https://github.com/gamegg65650-byte/encore-3d-lyric-video/releases/download/v1.0.0/Rihanna.-.Dont.Stop.The.Music.Encore.60fps.mp4"><img src="docs/frames/rooftop.jpg" width="100%" alt="Download Encore — three dancers on a neon rooftop above the city"></a>
</p>

<p align="center">
  <a href="https://github.com/gamegg65650-byte/encore-3d-lyric-video/releases/download/v1.0.0/Rihanna.-.Dont.Stop.The.Music.Encore.60fps.mp4"><img src="docs/download.svg" width="300" alt="Download Full Video"></a>
</p>

<p align="center">
  <strong>4:27</strong> · 1080p · 60 fps · Stereo · MP4 · 708 MB<br>
  <a href="https://github.com/gamegg65650-byte/encore-3d-lyric-video/releases/tag/v1.0.0">Release notes and file details</a>
</p>

## How the video came together

### 1. Prepare the music and lyrics

[Vocal Remover](https://vocalremover.org/) separated the vocal and instrumental tracks. The isolated vocal drove the mouth animation, while the finished video kept the original mix.

The lyrics came from [Jam-Jam](https://jam-jam.org/) in TXT, LRC, SRT, VTT and JSON formats. The JSON file supplied start and end times for individual words. We adjusted the line breaks and highlight timing to match the vocal phrasing.

### 2. Make room for the words

An HTML design study established the dark backgrounds, neon accents and two-line typography. The first line uses Impact, and the second uses Georgia Italic. Each line scales to fit the space beside the dancer. As she changes sides, the text moves to the opposite side of the frame.

![The dancer on the right and two lines of lyrics on the left against a mountain sunset](docs/frames/sunset.jpg)

*00:45 — The shaded area behind the lyrics keeps both lines readable against the sunset.*

### 3. Choose a character and build the choreography

The first prototype came from an illustration processed in [Meshy AI](https://www.meshy.ai/). Uneven geometry made it difficult to animate, so we switched to a rigged GLB model by **Canino3d** from [Sketchfab](https://sketchfab.com/3d-models/free-stylized-cartoon-girl-rigged-character-dcaa822909ae4e04ad7eb85bc371a8c4).

The dance library contained 15 FBX files from [Adobe Mixamo](https://www.mixamo.com/), including six hip-hop variations and three house variations. In [Blender](https://www.blender.org/), we mapped the motion clips to the character’s skeleton and corrected the arm and leg orientations. We combined selected passages into three dance sequences and timed the changes to approximately 122.7 beats per minute.

### 4. Animate the face, hair and clothing

The character needed custom facial controls. We shaped the eyelids and eyelashes so they close together, then added a slight smile, eyebrow movement and glances toward the camera. The eyelids close faster than they reopen.

Vocal energy and frequency content control how far the jaw opens. Word timings help close the lips for sounds such as **m**, **p** and **b** and round them for vowels. This produces approximate lip sync. Individual phonemes were not manually animated.

We also corrected the skirt around the waist. A damped spring model gives the ends of the hair and the skirt hem a slight delay when the dancer turns or stops.

### 5. Direct the camera and stage the performance

A Blender camera orbits the character during a 47-second section. Across the full video, 21 camera moves bring the viewer closer to the dancer’s face or upper body. The camera pulls back for wider gestures, and brief changes in focus soften transitions between angles.

The performance moves between a city rooftop, a mountain sunset and a hall of neon arches. The two supporting dancers appear during five instrumental passages. Their hair, clothing colors and dance sequences distinguish them from the lead.

### 6. Connect the effects to the music and movement

The stage reflects the dancer, and the illuminated floor responds to the music. Lasers, haze and drifting particles add depth. The renderer projects each hand’s 3D position onto the screen so nearby letters can shift and brighten as a hand approaches. Fast gestures also produce a short motion blur.

![A close-up of the dancer reaching toward the highlighted lyrics in the neon hall](docs/frames/gesture.jpg)

*01:35 — The moving hand blurs while the face stays in focus.*

### 7. Render and check the final cut

Blender supplied the animated geometry and camera motion. [Python](https://www.python.org/) and [NumPy](https://numpy.org/) handled animation data and audio analysis. [ModernGL](https://moderngl.readthedocs.io/) ran the [GLSL](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language) shaders that rendered the character, environments, text and lighting. [OpenAI Codex](https://chatgpt.com/codex) assisted with scripting, troubleshooting and render automation.

[FFmpeg](https://ffmpeg.org/) combined **16,027 frames** with the original audio mix in an MP4 file using H.264 video and AAC audio at 320 kbps. We decoded the full export and compared the soundtrack with the original at the beginning, middle and end to check for drift.

## Credits and repository contents

- **Music:** “Don’t Stop the Music” performed by Rihanna. The original source URL for the local MP3 could not be verified.
- **Character:** [Free Stylized Cartoon Girl Rigged Character](https://sketchfab.com/3d-models/free-stylized-cartoon-girl-rigged-character-dcaa822909ae4e04ad7eb85bc371a8c4) by Canino3d, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Changes include material and clothing adjustments, facial controls, dance animation and color variants. The license refers to the character model.
- **Motion:** Adobe Mixamo. **Lyric timing:** Jam-Jam.
- **Images:** Three stills from the final Encore video.

The [full video with stereo audio](https://github.com/gamegg65650-byte/encore-3d-lyric-video/releases/tag/v1.0.0) is available in GitHub Releases. The original 3D assets, motion files, standalone audio, lyrics files and production scripts remain in the local production folder.
