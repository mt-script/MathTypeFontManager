# MathTypeFontManager

**Font encodings and compatible font copies for desktop MathType on Windows**

[Русский](README.ru.md) · **English**

**Current application version: 1.0.0.34**

MathTypeFontManager helps prepare fonts for equations when Cyrillic, accented letters or other national characters appear as incorrect symbols, disappear during export, or do not match the typeface used in a publication. It manages MathType font descriptions and ENC mappings and can create a separately named OTF family with Byte addressing, using the glyph outlines of your source font.

**[Download the application from mtscript.ru](https://mtscript.ru/documents/item/en/mathtypefontmanager#mathtypefontmanager-download)** · **[Read the illustrated user guide](docs/guide.en.md)**

This repository contains documentation and screenshots. GitHub **Code → Download ZIP** downloads these materials, not the Windows application. The executable application and its source code are not included here.

![MathTypeFontManager Connections tab](docs/images/connections-en.webp)

*The supplied screenshots illustrate the 1.0.0.31 interface; the current application version listed above is 1.0.0.34.*

## What it does

- Inspects physical glyphs in TTF/OTF fonts and supported font collections, including the styles within a family.
- Shows Unicode, glyph positions, Glyph ID and MathType MTCode mappings to help distinguish similar-looking characters.
- Opens, edits and saves ENC mappings and manages family entries in MathType's `FontInfo.ini`.
- Enables or disables a saved font connection without deleting the installed Windows font.
- Creates new OTF fonts and a shared Byte ENC through a language-profile wizard or a manually chosen glyph set.
- Provides coverage checks, drafts, font installation tools and recording of actual MathType/WMF/EPS test results.

Generated fonts keep the selected source letterforms rather than substituting a similar typeface. The result is a new font family, not an unchanged copy of the original font: the character set, addressing and some font tables differ. Check the final output in your publishing workflow.

## Quick start

1. Download the **complete distribution** from the product page. Extract `MathTypeFontManager.exe` together with its `data` folder and database, preserving the folder structure.
2. Start the program, choose the interface language and select the target MathType installation. If necessary, point it to that installation's working `Fonts\FontInfo.ini`.
3. Open the source font files. Select **Byte**. Word encoding remains under development.
4. For a new compatible font, use **Create OTF + ENC…**, select a profile and the required styles, and review the shared mapping. This operation requires a valid MT-Script license through MTFileTools.
5. Create the new family, install its OTF files, save its description to FontInfo and enable the connection. Use a distinct family name and keep the original font unchanged.
6. Restart MathType and test the new family in **Style → Define** and **Edit → Insert Symbol**, then test the formats you actually use, such as WMF or EPS in InDesign.

The guide includes a complete [Times New Roman example](docs/guide.en.md#times), an explanation of every main tab and command, and a manual workflow for existing encodings. The example uses your own legally usable font files; no Times New Roman files are included in this repository or provided by the manager.

## License-dependent functions

| Function | MT-Script license |
| --- | --- |
| View and diagnose fonts; inspect glyphs and mappings | Not required |
| Manually edit existing ENC mappings and configure FontInfo | Not required |
| Save drafts and install already prepared fonts | Not required |
| Create a new OTF family and its ENC, including manual glyph selection for a new font | Valid license required |

A separate MathTypeFontManager license is not required for registered users with a valid MT-Script license. The license check uses MTFileTools. MathType, Windows, InDesign and source-font usage rights remain separate. See the [MT-Script licensing page](https://mtscript.ru/mtscript/buy/en).

## Scope and limitations

The current documented workflow is **Byte encoding**, with at most 222 usable positions in a profile. The catalog documented with the supplied interface contains **132 language and character-set profiles**, not a guarantee of complete text support for 132 languages. Selected source styles must contain the required glyphs; the program does not draw missing characters. Complex shaping, right-to-left text and large CJK repertoires require separate validation and may not fit a Byte workflow.

A new encoding does not fix every EPS export, printing or font substitution problem. Verify keyboard input, all selected styles and your final publication. The program is independent of MathType and does not replace it.

## Updates

Use **Check for updates** for a manual check. Automatic background checks also run when due. An available update is installed after you choose **Update** and resolve any unsaved work. The updater replaces the executable **and the complete `data` folder** from the update package, keeping the previous pair available for recovery if the installation fails. For manual updates, use the complete official distribution as well.

## Help and related tools

- [Russian user guide](docs/guide.ru.md)
- [Official product page and download](https://mtscript.ru/documents/item/en/mathtypefontmanager)
- [MT-Script](https://mtscript.ru)
- [MT-Script video channel](https://www.youtube.com/@mt-script)
- [mt-script on GitHub](https://github.com/mt-script)

When reporting a font problem, include the program version, MathType version, exact font family and style, the chosen profile, and the export route that fails. Share a font file only if its license permits it.

Publication and trademark information: [NOTICE.md](NOTICE.md).
