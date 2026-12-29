# Anna Retouch

Anna Retouch 2.1 is an experimental Photoshop UXP script for portrait photographers. It highlights possible blemishes for review and separates colour and tone from fine texture on editable layers. Processing runs locally without a network connection or an external model.

## Try it on a copy

1. Download [Anna-Retouch-2.1.psjs](./Anna-Retouch-2.1.psjs) and open a duplicate portrait in Photoshop 25 or later. Use RGB at 8 or 16 bits per channel.
2. Optionally select a small area of skin to limit the effect.
3. Choose **File → Scripts → Browse** and select the downloaded script.
4. Scan and inspect the red overlay at 100% zoom. Check freckles, moles and fine facial hair carefully. The detector uses rules and can flag details you want to keep.
5. Review the resulting layers against the original before saving a separate layered copy.

## Development

The current release is a standalone script. Planned work includes improving scan and preview reliability across skin tones and lighting conditions, adding a plugin panel and exploring batch editing with individual review.

To report a problem, include your Photoshop version, operating system, image bit depth, steps to reproduce and any error message. Please keep client portraits private. Use a synthetic example if an image is necessary.

## Licence

[MIT](./LICENSE). Photoshop is required and licensed separately.
