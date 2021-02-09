For testing a live system with _emba_ run it as if you were testing static firmware, but with `/` as firmware path:

`sudo ./emba.sh -l ./logs/local_test -f /`

- Path for logs and firmware path are necessary for testing successfully
- Architecture will be detected automatically; you can overwrite it with `-a [ARCH]`
- Use `-A [ARCH]` if you don't want to use auto detection for architecture
- The paths `/proc` and `/sys` will be automatically excluded
- It improves output and performance, if you exclude docker    
`-e /var/lib/docker`