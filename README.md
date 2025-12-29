# Datasheet Template Fonts

Font assets for the Pawpaw Datasheet Template System.

## Fonts Included

### Inter Font Family

- `Inter-VariableFont_opsz,wght.ttf` - Variable weight (300-900)
- `Inter-Italic-VariableFont_opsz,wght.ttf` - Variable weight italic

**Source**: [rsms.me/inter](https://rsms.me/inter/)  
**License**: SIL Open Font License 1.1

### Alibaba PuHuiTi 3.0

Chinese font family with multiple weights:

- 35-Thin
- 45-Light  
- 55-Regular
- 65-Medium
- 75-SemiBold
- 85-Bold
- 95-ExtraBold
- 105-Heavy
- 115-Black

**Source**: [alibabafont.com](https://www.alibabafonts.com/)  
**License**: Alibaba PuHuiTi open source license (commercial use allowed)

## Usage

These fonts are designed to be used with the `typography.sty` in the datasheet template:

```latex
\setmainfont{Inter}[
    Path = assets/fonts/,
    Extension = .ttf,
    ...
]

\setCJKmainfont{AlibabaPuHuiTi-3}[
    Path = assets/fonts/PuHuiTi-3/,
    Extension = .otf,
    ...
]
```

## Downloading

Clone this repository into your template's `assets/fonts/` directory:

```bash
cd your-project/assets/
git clone https://github.com/64andrewwalker/datasheet-fonts.git fonts
```

Or use raw GitHub URLs for individual files.
