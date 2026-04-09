# Scripts

A collection of useful personal scripts.

## Installation

Run the following commands to install:

```bash
# Create the .local directory if it doesn't exist
mkdir -p ~/.local

# Clone this repository into the scripts folder
git clone git@github.com:ahkui/scripts.git ~/.local/scripts

# Add the bin directory to your PATH
# Add this line to your ~/.bashrc, ~/.zshrc, or equivalent profile file:
export PATH="$HOME/.local/scripts/bin:$PATH"
```

After modifying your profile file, remember to apply the changes by running `source ~/.bashrc` (or the equivalent for your shell).
