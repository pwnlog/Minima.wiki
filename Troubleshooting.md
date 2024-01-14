# Troubleshooting

- [BSPWM](#bspwm-errors)
- [BSPWM Black Screen](#bspwm-black-screen)
- [Polybar](#polybar)

## BSPWM Errors

Any bspwm errors can be seen in the following file:

```sh
cat ~/.xsession-errors
```

Steps:
1. Login to bspwm and you get a black-screen 
2. Reboot
3. Login to the native desktop environment or another window manager such as i3
4. Read the log file using `cat ~/.xsession-errors`.

## BSPWM Black Screen

If bspwm results in a black screen, it could be because of the following reasons:
- Permissions in `~/.config/`.
- MACL permissions such as SELinux.
- Missing configuration files in `~/.config`.

The configuration folders that are within Minima `config` folder must be in the user's `~/.config` directory.

## Polybar

If you cannot see the polybar it could be for the following reasons:
- Polybar version is not 3.6.3 or above
- The bspwmrc script is not executing the polybar script