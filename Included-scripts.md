### `amq_encode.sh`

2-pass VP9 encoding with CRF 20. Generates output files named `720.webm`, `480.webm`, `360.webm`, and `0.mp3`.
You may need to specify additional video filters if your source file is inadequate.

Options:

- `-vf`: will prepend your desired filters before the `scale` and `setsar` filters
- `-crf`: will override the default CRF of 20
- `-skip`: will skip encoding a resolution. Valid options are `720`, `480`, `360`, `0`. Can have multiple `-skip` options to skip a bunch of resolutions.
- any other ffmpeg options should also get passed through if specified

Outputs to directory `./source/`

### `amq_mux.sh`

Muxes a clean audio track to all files in the specified input directory.
Make sure your clean audio file is synced to and already about the same length as the video files.

This will ignore an existing MP3 file in the input directory and instead encode directly from your clean file to a new MP3.
The drawback is that it won't truncate the clean to the same length as the existing MP3, so it's best to make sure your clean is the same duration as your video.

Options:

- `-a`: path to clean audio file
- `-i`: path to folder containing videos to be muxed. Usually, you want to choose `source` to use the outputs from `amq_mux.sh`

Outputs to directory `./clean/`

### `amq_volume_norm.sh`

Adjusts audio levels to -18 dB and -1 dB peak.
`norm` is a misnomer as it doesn't actually normalize audio, but just applies gain to each file as needed.
However, I am an ape and won't rename it at this point.
Depends on `amq_volume_detect.sh`.

Options:

- `-i`: path to input file

Outputs to directory `./norm/`

### `amq_volume_auto.sh`

Applies `amq_volume_norm.sh` to all files in the specified directory.

Options:

- `-i`: path to folder containing videos to be adjusted

Outputs to directory `./norm/`

### `amq_volume_detect.sh`

Wrapper for the `-af volumedetect` filter in ffmpeg. Extracts values for `mean_volume` and `max_volume` into shell variables and calculates the difference between `mean_volume` and `target_mean` as specified in `amq_settings.sh`.

Options:

- `-i`: path to input file

Does not produce any output besides assigning some shell variables.

### `amq_settings.sh`

Shared settings between the scripts, including things like desired audio levels and audio bitrates.
Place this in the same directory as the other scripts or none of them will work.