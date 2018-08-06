in ssh config `~/ssh/config` add ForwardX11 under corresponding host section:
```
ForwardX11 yes
```

### Sanity check
0. Start `XQuartz.app`
1. In `XQuartz.app > XQuartz > Preferences > Pasteboard` check all options
2. SSH to the server
3. `echo $DISPLAY` to return something similar to "localhost:10.0"
4. `echo $DISPLAY` to produce the same output inside TMUX session
5. `xeyes` to start simple X11 app on local machine
6. `ls * | xclip -sel c` to load ls output to local clipboard
7. in vim set X11 register with `set clipboard=unnamed`
8. copy paste in VIM to share clipboard with local machine.

### Side effects:
1. Vim yank has a noticable delay
2. It's neccessary to restart vim inside TMUX when reconnecting