For Demo and Testing Purpose, the device can use pre-recorded images.

You need to enable it in the configuration and also provide the needed files on the SD-Card.

One image per round gets used, starting with the first image for the first round.

For the reference image and the alignment also the first image gets used.

Once the last image got reached, it starts again with the first one.

## SD-Card Structure
```
demo/
├── 520.8983.jpg
├── 520.9086.jpg
├── 520.9351.jpg
├── ...
└── files.txt
```

- The jpg files can have any name.
- The `files.txt` must contains a list of those files, eg:
  ```
  520.8983.jpg
  520.9086.jpg
  520.9351.jpg
  ```