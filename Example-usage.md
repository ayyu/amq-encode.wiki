### 1. Encoding video

The `amq_encode.sh` mostly gets called the same way that you would call an ffmpeg command, and will pass parameters as needed.
This is usually the first thing you will use.

First, pick your start and end timestamps from your source video, ideally to the millisecond level. You can use a player capable of frame advancing and millisecond display to do this. [mpv](https://mpv.io/) works quite well. You can also use an audio editor to do this.

Pass them to `amq_encode.sh` with the `-ss` and `-to` options, respectively.

```bash
amq_encode.sh -i "[LowPower-Raws] Tokyo 7th Sisters (Bluray-1080p).mkv" -ss 58:05.679 -to 1:00:48.491
```

Once this is done, your (unclean) outputs will be in the `source` folder.

I would recommend saving your command in a `.sh` file for future reference, perhaps making it a bit more readable:

```bash
amq_encode.sh \
  -i "[LowPower-Raws] Tokyo 7th Sisters (Bluray-1080p).mkv" \
  -ss 58:05.679 -to 1:00:48.491
```

I've lost timestamps in the past for uploads that needed corrections, and cba finding them again.

### 2. Audio levels

If the audio plays cleanly enough from the source and you are content, you can adjust the audio levels automatically to -18 dB LUFS and -1 dB peak with this script, pointing it to the `source` folder like so:

```bash
amq_volume_auto.sh -i "source"
```

which will produce outputs in a `norm` folder that you can then upload.

### 3. Muxing clean audio

However, if your source video has SFX/talking/whatever and needs to be muxed with a clean version of the audio, you'll have some more work to do.

First, sync your clean audio to the video. This may take some editing in the software of your choice. If you're poor/not a pirate you can use Audacity and line up the waveforms/spectrograms as best as you can.

Once you have your clean audio, you can mux it with your previously encoded output video with this script:

```bash
amq_mux.sh -i "source" -a "clean.wav"
```

where the options `-i` points to your video folder and `-a` points to your clean audio file.
This generates outputs in a `clean` folder.

Then apply the same audio adjustment as in step 2, but pointing to your `clean` folder instead of `source`:

```bash
amq_volume_auto.sh -i "clean"
```

You can now upload the contents of your `norm` folder.
Yes, I am aware that this introduces generation loss but it's minimal at the prescribed bitrate.