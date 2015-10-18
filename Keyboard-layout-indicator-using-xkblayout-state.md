You can use this snippet to create a simple keyboard layout indicator using command line utility
[xkblayout-state](https://github.com/nonpop/xkblayout-state).


``` python
status.register("shell",
    command = "xkblayout-state print %s",
    interval = 5,
    on_leftclick = "xkblayout-state set +1",
    on_rightclick = "run",
    )
```