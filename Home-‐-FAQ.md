# FAQ

## Mac (darwin) doesn't let me run the command `gmmmkvextract`, and asks me to move it to the trash

You can try signing and removing from quarantine the command, do this:

```shell
codesign --force --deep -s - ./gmmmkvsubsextract && xattr -rd com.apple.quarantine ./gmmmkvsubsextract
```

