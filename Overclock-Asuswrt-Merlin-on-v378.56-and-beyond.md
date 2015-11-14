ASUS further lockdown overclocking of their routers with the introduction of recent firmwares. These changes were picked up since 378.56 release of Merlin firmware. ASUS does it in a way that at certain interval `clkfreq` in NVRAM will be overwritten to its default value stored in CFE.

Luckily as of 378.56, the lockdown is pretty simple to workaround. Include these this statement in `/jffs/scripts/init-start`:

```
nvram set clkfreq=x,y
```

and include these two lines in `/jffs/scripts/services-stop`:

```
nvram set clkfreq=x,y
nvram commit
```

where `x` is your CPU clock frequency and `y` is the DRAM clock frequency.

/jffs/scripts/init-start is for cosmetic purpose so that right clock will be displayed on WebUI. /jffs/scripts/services-stop is the meat and hence we also call `nvram commit` to persist to flash memory.

Note that some users report `clkfreq` will be restored back to default overnight. Hence, the cosmetic surgery in /jffs/script/init-start is short-lived. You might skip it altogether. Simply keep `/jffs/services-stop`.

This is a temporary workaround. Hopefully someone with more brain can figure out a better solution.