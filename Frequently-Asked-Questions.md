## Historical FAQ (pre-2021 builds)

 1. How do I run `NFIQ2`?
    * The shipping versions of `NFIQ2` have several parameters. To calculate the overall NFIQ 2 value for a single image:
      ```sh
      # WSQ images
      ./NFIQ2 SINGLE finger.wsq WSQ false false
      # BMP images
      ./NFIQ2 SINGLE finger.bmp BMP false false
      ```
    * If you are running on the `iso_wg3` branch, the `nfiq2rf.yaml` *must* be in the current working directory.
 2. My `BMP` image does not work.
    * The `BMP` parsing in the shipping versions of the `NFIQ2` binary is very minimal. It only supports 8-bit grayscale images with 256 colors and no compression. If you think your image is 8-bit and still not working, try to convert with this command using `convert` from [ImageMagick](https://imagemagick.org/) under Linux:
      ```sh
      convert INPUT.BMP -depth 8 -compress None -colorspace Gray -colors 256 BMP3:OUTPUT.bmp
      ```