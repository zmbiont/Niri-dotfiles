# Dotfiles

Personal configuration files for Arch Linux, managed with **GNU Stow**.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cce95d9c-9c22-4214-9daa-7ce41286d162" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2395c1ab-a840-416b-86a3-9660e560509d" />





## Environment

| Component | Package |
|---|---|
| OS | Arch Linux |
| Window Manager | Niri |
| Shell | Noctalia |
| Terminal | Kitty |
| Dotfiles Manager | GNU Stow |
| Version Control | Git |

## Repository Structure

```text
dotfiles/
├── kitty/
│   └── .config/kitty/
├── niri/
│   └── .config/niri/
├── noctalia/
│   └── .config/noctalia/
├── packages/
│   ├── pacman.txt
│   └── aur.txt
├── .gitignore
└── README.md
```

## Dependencies

- Arch Linux
- Git
- GNU Stow
- Niri
- Noctalia
- Kitty

## Installation

### 1. Install dependencies

```bash
sudo pacman -S git stow niri kitty
```

Install Noctalia using your preferred package source.

### 2. Clone the repository

```bash
git clone https://github.com/USERNAME/dotfiles.git ~/dotfiles
cd ~/dotfiles
```

### 3. Deploy configurations

```bash
stow kitty niri noctalia
```

GNU Stow creates symlinks in your home directory pointing to the repository.

## Package Lists

The `packages/` directory contains manually maintained package lists:

- `pacman.txt`: Official repository packages.
- `aur.txt`: AUR and external packages.

Install official packages with:

```bash
sudo pacman -S --needed - < packages/pacman.txt
```

Install AUR packages with:

```bash
yay -S --needed - < packages/aur.txt
```

## Updating

```bash
cd ~/dotfiles
git pull
```

After editing configurations, commit and push changes:

```bash
git add .
git commit -m "Update dotfiles"
git push
```

## Notes

- Back up existing configurations before deploying.
- Review symlink conflicts before running Stow.
- Package lists may require adjustments depending on the system.
