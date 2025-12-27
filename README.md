# nixchk


`nixchk` is a fast, parallel upgrade checker for Nix profiles. It scans the user’s profile, identifies only **primary‑output** packages, extracts their real versions from derivation metadata, compares them against the latest versions in `nixpkgs`, and displays the results in a clean, colorized table. Secondary outputs (`-bin`, `-man`, `-dev`, etc.) are ignored to avoid false positives.

---

## Features

- **Accurate version detection**  
  Uses `nix show-derivation` to read real package versions instead of parsing store paths.

- **Primary‑output only**  
  Skips secondary outputs that cannot be meaningfully upgraded.

- **Parallel evaluation**  
  Checks multiple packages at once for speed.

- **Pretty output**  
  Clean, aligned table with alternating row colors for readability.

- **Zero noise**  
  No job‑control messages, no background spam, no clutter.

---

## Usage

Simply run:

```sh
./nixchk
```
---

## Example Output

```output
./nixchk
→ Collecting installed packages…

→ Checking nixpkgs for newer versions (parallel)…


No updates available

Installed primary-output packages:

Package                   Installed            Available
bat                       0.26.1               0.26.1
dfc                       3.1.1                3.1.1
fastfetch                 2.56.1               2.56.1
fd                        10.3.0               10.3.0
glances                   4.3.3                4.3.3
htop                      3.4.1                3.4.1
inxi                      3.3.39-1             3.3.39-1
iotop-c                   1.30                 1.30
jq                        1.8.1                1.8.1
lolcat                    100.0.1              100.0.1
lsof                      4.99.5               4.99.5
lynx                      2.9.2                2.9.2
nethogs                   0.8.8                0.8.8
newsboat                  2.41                 2.41
nh                        4.2.0                4.2.0
nix-search-cli            0.2-unstable-2024-09-24 0.2-unstable-2024-09-24
nixfmt                    1.1.0                1.1.0
nnn                       5.1                  5.1
nps                       0.2.12               0.2.12
nvd                       0.2.4                0.2.4
nvs                       1.12.1               1.12.1
ripgrep                   15.1.0               15.1.0
python3.13-s-tui          1.2.0                1.2.0
speedtest-rs              0.2.0                0.2.0
sqlite                    3.50.4               3.50.4
tealdeer                  1.8.1                1.8.1
tree                      2.2.1                2.2.1
```

