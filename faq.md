# Frequently Asked Questions

1. My `BMP` image does not work.
   * The `BMP` parsing in the shipping versions of the `NFIQ2` binary is very minimal. It only supports 8-bit grayscale images with 256 colors and no compression. If you think your image is 8-bit and still not working, try to convert with this command using `convert` from [ImageMagick](https://imagemagick.org/) under Linux:
     ```sh
     convert INPUT.BMP -depth 8 -compress None -colorspace Gray -colors 256 BMP3:OUTPUT.png
     ```