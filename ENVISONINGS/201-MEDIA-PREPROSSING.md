# 201 - Media Preprocessing

## Purpose

Media Preprocessing creates a thumbnail for each Media Item so Media Manager can present media in a smaller form during management and browsing.

Each Media Item has a PNG thumbnail that is 400 pixels wide. Its height is calculated from the media's aspect ratio and rounded to a whole pixel. Media is always scaled to 400 pixels wide, including when the original is smaller. The thumbnail filename is based on the original media filename and ends in `-thumb.png`.

For example, media stored as `family-photo.jpg` has a thumbnail named `family-photo-thumb.png`.

## Creating a Thumbnail

After media is imported into Media Manager, the application creates the associated thumbnail as part of Media Preprocessing. The original media remains available as the full-size Media Item; creating a thumbnail does not replace or modify the original file. The thumbnail is stored in the same directory as its original media file. If the original Media Item is deleted, its thumbnail is deleted too and is not retained separately.

The thumbnail keeps the original shape by preserving its aspect ratio. Image orientation metadata is applied before the thumbnail dimensions are calculated. For oriented media with width `W` and height `H`, the thumbnail dimensions are 400 pixels wide by `round(400 * H / W)` pixels high.

For a video Media Item, the thumbnail is created from the video's first frame.

## Processing Tools

For the MVP, Media Preprocessing uses ImageMagick to apply image orientation, resize the image, and write the PNG thumbnail. ImageMagick's `-auto-orient` operation applies the image's orientation metadata before the thumbnail dimensions are calculated.

ImageMagick is used for video thumbnail processing too. It uses its FFmpeg video delegate to decode the first frame, so FFmpeg must be available to Media Manager and the installed ImageMagick build must include video delegate support.

If ImageMagick cannot process a source image, or FFmpeg video decoding is unavailable or fails, thumbnail creation fails and the default error-image behavior applies.

References: [ImageMagick command-line options](https://imagemagick.org/command-line-options/) and [ImageMagick video handling](https://usage.imagemagick.org/video/).

The thumbnail is a derived representation of the Media Item. It does not create a separate Media Item. If thumbnail creation fails, Media Manager uses a default error image as the thumbnail for that Media Item.

## Use of Thumbnails

The thumbnail is available to the application wherever a smaller representation of the Media Item is useful. The full-size original remains the source for viewing or other media operations that require the original. Media Upload includes the thumbnail with its original Media Item.

Creating a thumbnail is part of local Media Preprocessing. It does not perform Media Upload, Collection Deploy, or Event Publish.

## Relationship to Media Import

Media Import copies source media into Media Manager's local `Media` directory. Media Preprocessing creates a thumbnail for each imported Media Item.

The thumbnail is stored alongside its original file in the local `Media` directory. The filesystem architecture's metadata and index schemas remain to be defined, including how they represent the thumbnail.

## Open Questions

The following details need further envisioning or specification:

- How ImageMagick and FFmpeg are packaged and made available to Media Manager on supported systems.
- Which source image and video formats are supported by the MVP installation.
- How the default error image is selected and where it is stored.
- How metadata and directory indexes represent thumbnail files.
- How thumbnail creation failures are reported and whether they can be retried independently of Media Import.

## Guiding Principle

Every Media Item has a PNG thumbnail stored beside its original and named from the original filename with the suffix `-thumb.png`. The thumbnail is 400 pixels wide and preserves the oriented media's aspect ratio with its height rounded to a whole pixel. It is deleted with its original and is not retained separately. Video thumbnails use the first frame. If creation fails, a default error image is used. Media Upload includes the thumbnail with its original Media Item.
