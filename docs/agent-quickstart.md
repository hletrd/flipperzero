# Set up flipperzero with a coding agent

```sh
claude "Set up https://github.com/hletrd/flipperzero by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- Check that `git`, `make`, `curl` and `python3` exist. If something is missing, tell the user and ask before you install it. If not, carry on without asking.
- The build downloads the Momentum firmware and its compiler, needs about 3 GB of disk and took 25 minutes with 8 threads. Tell the user before you start.
- Do not flash the Flipper or write to an SD card unless the user asks for it.
- Follow [Steps](#steps) and stop there. The last command should print the folder of the update package:

  ```text
  forks/momentum/dist/f7-C/f7-update-mntm-HEAD-a663836b
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Flash Momentum to my Flipper." This replaces its firmware; `make flash-momentum` needs the Flipper connected over USB.
- "Back up my SD card, then fill it with the apps and databases." The agent runs `make sd-backup`, `make submodules` (several GB) and `make sd-deploy`. These scripts are written for macOS.
- "Which firmware fits my use?" See the [comparison](firmware/comparison.md).

## Steps

```bash
git clone https://github.com/hletrd/flipperzero.git
cd flipperzero
make help
git submodule update --init --recursive forks/momentum
make build-momentum
ls -d forks/momentum/dist/*/f7-update-*
```
