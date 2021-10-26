Don't use MP3/FLAC for your final cleans to be muxed

They add some amount of silence to the beginning and end of the file, so your audio will be slightly out of sync with the video if they were originally synced properly in your editing software.

Once you've finished editing your clean, export it as some other format. WAV works fine. You can of course still use MP3/FLAC for your sources to be edited (as long as they are of acceptable quality).
Audio quality

Generally, lossy codecs save space by discarding information that's humanly inaudible. The more compression, the lower the cutoff frequency gets. MP3 @ 320K CBR usually cuts off at 20-22 kHz, so it's usually safe to use it as a source, but anything at lower bitrates gets worse rapidly. YMMV. Lossless files do not have this limitation.

People will hate on you for using a 320K source for a 320K encode, but the differences are inaudible to human ears so you can safely dismiss them as mindless Redditors. However, using audio sources with clear degradation in quality (e.g. 128K YouTube rips) is noticeably worse, so avoid this at all costs unless you are encoding an obscure web-only release with no released OSTs.

You can use Spek to visualize this.
Fixing 3:2 pulldown, 30 FPS > 24 FPS

If your source file is 29.97 fps and has a duplicated frame once every 6 frames, you can fix it in your encode by adding the following argument to your encode command:

```bash
-vf "fps=30000/1001,fieldmatch,decimate"
```

If you require deinterlacing as well, do this instead:

```bash
-vf "fps=30000/1001,fieldmatch,yadif,decimate"
```

See this Wikipedia entry if you're a nerd.

I will cover more corner cases and corrections as they come up or I remember them, which won't be very often due to my feeble arthritic brain.