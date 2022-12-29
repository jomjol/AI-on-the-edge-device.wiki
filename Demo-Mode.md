For Demo and Testing Purpose, the device can use pre-recorded images.

You need to enable it in the configuration and also provide the needed files on the SD-Card.

One image per round gets used, starting with the first image for the first round.

For the reference image and the alignment also the first image gets used.

Once the last image got reached, it starts again with the first one.


## Example Demo
You can use the following demo or create your own one.
Just install it using the OTA Update functionality.

 - [demo.zip](https://github.com/jomjol/AI-on-the-edge-device/files/10320454/demo.zip)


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

