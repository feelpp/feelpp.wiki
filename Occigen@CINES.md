# Documentation

The official FAQ is available at the following [link](https://www.cines.fr/en/supercomputing-2/faq-hpc/).

# Bashrc profile

If you are using a .bashrc file, it won't be read until you add those line in a .profile file in your home directory:
```
# if running bash
if [ -n "$BASH_VERSION" ]; then
    # include .bashrc if it exists
    if [ -f "$HOME/.bashrc" ]; then
    . "$HOME/.bashrc"
    fi
fi

# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/bin" ] ; then
    PATH="$HOME/bin:$PATH"
fi
```

# Troubleshooting

## I cannot find my screen/tmux session when logging back to Occigen

Occigen seems to be using several access nodes to balance the load. You probably ended up on a different node from which you launched your previous screen.


