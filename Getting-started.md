## Requirements

- `bash`
  - if you're on Windows 10, you can use [WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10).
  - if you're on older Windows versions, it might be time to upgrade.
  - OS X/Linux users know what they're doing.
- `ffmpeg` and `ffprobe`
  - in bash, do `sudo apt update && sudo apt install ffmpeg`
- some level of comfort using a terminal
  - This might be a tall ask.

## Installing

Probably the easiest way to do this would be to put the scripts in a folder under your home folder (e.g. `/home/amq_scripts/`), then do:

```bash
sudo install /home/amq_scripts/*.sh /usr/local/bin/
```

You should be able to run the scripts from any directory after doing that.
Make sure all the scripts are in the same folder as several of them depend on each other.
