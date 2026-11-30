# LightCraft Presets

A free community collection of presets for **LightCraft by ArtCraft**.

## Project guides

- [Welcome](WELCOME.md)
- [Preset catalog](PRESETS.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)
- [License overview](LICENSES.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security notes](SECURITY.md)
- [Contributor acknowledgements](CONTRIBUTORS.md)

## Install

Follow the [illustrated install guide](docs/INSTALL.md): download the ZIP, import it from LightCraft without extracting it, then open **Window → Profile Browser**.

## Download

Get the [first curated bundle (v1.0.0)](https://github.com/ltmuzza777-source/lightcraft-presets/releases/download/v1.0.0/lightcraft-free-presets-v1.0.0.zip).

It contains 631 presets from five source collections, with Lightroom files and LightCraft-native conversions, plus 408 LUTs from seven source collections. Ten collections without redistribution licenses and one with unclear terms were excluded.

**Compatibility:** The bundle was checked with LightCraft **0.22.0** (2026-11-29). Other versions may behave differently.

Each collection keeps its own upstream license; there is no single license for the whole bundle. Read LICENSES.md and the full notices in THIRD_PARTY_LICENSES/ inside the archive before reusing or redistributing files.

## LightCraft resources

- [Get LightCraft](https://getartcraft.com/apps/lightcraft)
- [LightCraft source repository](https://github.com/storytold/lightcraft)
- [LightCraft releases](https://github.com/storytold/lightcraft/releases)

## Optional tools

### SAM 3 image segmentation

[Open the official SAM 3 page on Hugging Face](https://huggingface.co/facebook/sam3).

To get the model files:

1. Sign in to Hugging Face or create an account.
2. Review and accept the access conditions; the page may ask you to request access.
3. After access is granted, open **Files and versions** and download the needed files. The model files commonly used with this setup are `vocab.json`, `merges.txt`, and the `.safetensors` weights (about 3.4 GB total). Approval time varies; it may take minutes to hours.

Hugging Face currently says access requires agreeing to share your Hugging Face account information with Meta. Check the model page for the current terms, files, and sizes. This repository links to SAM 3 but does not host or redistribute its weights.

## Contributing

Pull requests are welcome. Only submit presets or LUTs you created or have permission to share. Include the creator, source, license, and LightCraft version if known. Keep any existing copyright and license notices.

## Security

The maintainer reports that MiniMax Code scanned the original submitted preset bundle for viruses. See [SECURITY.md](./SECURITY.md) for details.

## Contributors

See [CONTRIBUTORS.md](./CONTRIBUTORS.md) for the project maintainer and AI assistance acknowledgements.

## License

There is no blanket license for this repository. New contributions need clear license terms before they are added.
