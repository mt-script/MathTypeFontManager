# MathTypeFontManager: user guide

[Project overview](../README.md) · [Русское руководство](guide.ru.md)

**Application version: 1.0.0.34.**

<a name="mathtypefontmanager"></a>

<a name="mathtypefontmanager-download"></a>

[Download MathTypeFontManager ↓](https://mtscript.ru/documents/item/en/mathtypefontmanager#mathtypefontmanager-download)

**Download the manager and use its font inspection, diagnostics and manual encoding editor without an MT-Script license.** Creating new OTF fonts and their encodings, including builds with manually selected glyphs, requires a valid MT-Script license. No separate manager license is required.

The application version documented by this repository is 1.0.0.34. Screenshots illustrate the 1.0.0.31 interface; the profile inventory below refers to that catalog version. This guide covers desktop MathType for Windows and Byte encoding. Word encoding remains under development.

How do I add a custom font to MathType? Why are Cyrillic characters garbled in equations, why do symbols disappear in MathType EPS files, and why does an equation look correct in Word or MathType but display incorrectly when placed in Adobe InDesign? **MathTypeFontManager** addresses font addressing and encoding issues and helps prepare fonts whose appearance matches the surrounding publication text.

Inspect physical glyphs, verify character mappings, create and save ENC encoding files, manage font entries in FontInfo.ini and, most importantly, automatically build a new OTF family with Byte addressing prepared specifically for MathType. Selected letterforms come from the source font, rather than a similar-looking substitute. For example, you can prepare a Times New Roman-based family containing Cyrillic and Latin characters and install it alongside the original.

<a name="problem"></a>

## Why MathType displays wrong symbols or garbled characters in EPS

Installing a font in Windows is not the same as configuring it for MathType. Modern fonts normally have Unicode character maps, while some MathType workflows need a specific mapping between glyph addresses and MTCode mathematical character codes. Problems are particularly apparent when equations are exported as EPS or WMF: the equation data can remain correct even if the graphical representation displays the wrong characters.

MathType's developer and publishing professionals have documented these issues:

- [WIRIS, TechNote 145 — CJK, Cyrillic, and special characters garbled or missing in InDesign](https://docs.wiris.com/en_US/cjk-cyrillic-and-special-characters-garbled-or-missing-in-indesign). Asian, Cyrillic and some special characters can look correct in MathType but become distorted or disappear after an EPS is placed in InDesign. WIRIS recommends PDF for affected equations. This workaround does not create an encoding for a particular custom font.
- [WIRIS — Font knowledge (MathFlow; mechanism shared with MathType)](https://docs.wiris.com/en_US/reference/font-knowledge). The documentation describes the application's font encoding knowledge, checking an encoding through Edit → Insert Symbol, and extending font knowledge through FontInfo.ini. When the encoding is Unknown, merely installing a font in Windows does not establish its compatibility.
- [WIRIS — Missing or substituted symbols in documents submitted for publication](https://docs.wiris.com/en_US/conversion-and-compatibility/missing-or-substituted-symbols-in-documents-submitted-for-publication). Symbols may be substituted or lost when a publishing system creates a PDF using different fonts. For conflicts involving Symbol, WIRIS recommends Euclid Symbol and Euclid Extra.
- [Inera — MathType equations are correct in my Word file, but .eps equation files contain errors](https://support.inera.com/support/solutions/articles/11000075632-mathtype-equations-are-correct-in-my-word-file-but-eps-equation-files-contain-errors). This support article describes correct equations in Word with incorrect symbols in EPS and recommends an updated FontInfo.ini.
- [RUDTP forum — MathType and InDesign FAQ (Russian)](https://forum.rudtp.ru/threads/mathtype-i-indesign-faq.56588/). Publishing professionals discuss incorrect Cyrillic output and manually registering cyrfont.enc in FontInfo.ini. Such an ENC works only with a font whose addressing matches the encoding; assigning it to an arbitrary font does not establish that compatibility.
- [Adobe Community — Mathtype eps equation symbols collapsed in InDesign](https://community.adobe.com/questions-671/mathtype-eps-equation-symbols-collapsed-in-indesign-1625124). Users discuss distorted mathematical symbols in EPS files using Arno Pro and STIX General, even with the fonts installed.

MathTypeFontManager automates the preparation of fonts, their mappings and their registration for MathType. It does not edit existing EPS files or fix every rendering problem. Missing fonts on another workstation, PDF font substitution, printer drivers, EPS limitations and the receiving application may also need attention.

See also our guide to [creating a MathType encoding file](https://mtscript.ru/documents/item/en/create-mathtype-encoding-file).

<a name="byte"></a>

## Understanding Byte, ENC, Unicode and MTCode

Imagine that a font contains a glyph for the Cyrillic letter Ё. Windows identifies that character by Unicode U+0401. For a Byte workflow, MathType must address the correct glyph and know its mathematical meaning. In the Russian profile, for example, Ё is assigned byte A8 and MTCode 0401. This is not simply renaming a font or truncating Unicode to a single byte.

| Term | Meaning |
| --- | --- |
| Glyph (Glyph ID, GID) | The actual drawing of a character in a physical font file. GIDs can differ between styles. |
| Unicode | The character code, such as U+0410 for Cyrillic А. The visually similar Latin A has a different code, U+0041. |
| Byte | A one-byte address in the selected mapping. The manager allows up to 222 positions: 20–7E, 80–9F, A1–FF (hexadecimal). Reserved positions are excluded. |
| MTCode | MathType's character meaning. It often matches Unicode but not always; verify it against the reference catalog and Insert Symbol. |
| ENC | A mapping file linking byte positions to MTCode values. A shared family encoding must agree with all of its styles. |
| FontInfo.ini | The MathType configuration file that associates a family with its encoding and other font information. The manager edits the relevant entry rather than replacing the entire file. |
| OTF | A newly prepared OpenType file (CFF1) with the required addressing. It retains the source drawings and principal metrics of the selected glyphs under a separate family name. |

### Why a new font is sometimes needed as well as an ENC file

If a physical font already has compatible byte addressing, an appropriate ENC and FontInfo.ini entry may be enough. If the desired glyphs exist only in an ordinary Unicode map, assigning an arbitrary ENC does not create those physical byte positions. The **Create OTF + ENC…** wizard creates a consistent pair of a new font and its shared encoding.

The original TTF or OTF files remain unchanged. The new family uses the selected source glyph outlines, principal dimensions and distinct styles. It lets you retain the original visual design in equations. It is not a byte-for-byte copy: the names, outline format (when converting TrueType to CFF1) and table set change, and Byte has a limited character repertoire. Rasterization, hinting and complex OpenType features can differ. Always check the final output before publication.

<a name="languages"></a>

## Languages and automatic Byte encodings

Version 1.0.0.31 contains **132 Byte profiles: 128 language and character-set profiles, plus four regional group profiles**. They represent 76 distinct byte-to-MTCode maps; some profiles share mappings but have different mandatory characters, names or suffixes. Each template includes 95 printable ASCII positions and its own additional characters. Depending on the selected profile, up to 220–222 positions can be used; some templates have fewer.

Prepare mappings for Russian, Ukrainian, Belarusian, Kazakh, Bashkir, Tatar and other Cyrillic languages; German, French, Polish, Czech and other Latin-based languages; Greek, Armenian, Georgian, Arabic, Hebrew, Hindi, Thai and many more. Chinese, Japanese and Korean profiles provide selected sets, including mathematical characters and particular writing-system subsets.

<details>
<summary>Full list of 132 Byte profiles in version 1.0.0.31</summary>

**Regional groups:** Cyrillic · PTCyrillic (`PTCyrillic`); Central Europe · LatinCE (`LatinCE`); Western Europe · LatinWest (`LatinWest`); Greek group · Greek (`Greek`).

**Language and character-set profiles:** Abkhaz · with Ҕ and Ҧ (`Abk`); Azerbaijani · Cyrillic (`Azc`); Azerbaijani · Latin (`Aze`); Albanian (`Alb`); Altai (`Alt`); Arabic (`Ara`); Armenian (`Arm`); Assamese (`Asm`); Afrikaans (`Afr`); Bambara (`Bam`); Basque (`Bas`); Bashkir (`Bak`); Belarusian (`Bel`); Bengali (`Ben`); Bulgarian (`Bul`); Bosnian · Latin (`Bos`); Breton (`Bre`); Buryat (`Bua`); Welsh (`Wel`); Hungarian (`Hun`); Wolof (`Wol`); Vietnamese · precomposed (`Vie`); Hawaiian (`Haw`); Galician (`Gal`); Greek · modern (`Ell`); Georgian · Mkhedruli (`Geo`); Gujarati (`Guj`); Danish (`Dan`); Hebrew (`Heb`); Igbo · basic letters (`Ibo`); Yiddish (`Yid`); Indonesian (`Ind`); Irish (`Ire`); Icelandic (`Isl`); Spanish (`Spa`); Italian (`Ita`); Yoruba · basic letters (`Yor`); Kazakh · Cyrillic (`Kaz`); Kalmyk (`Kal`); Kannada (`Kan`); Catalan (`Cat`); Kyrgyz (`Kir`); Chinese · math, traditional (`Zht`); Chinese · math, simplified (`Zhs`); Chinese · Pinyin (`Zhp`); Chinese · Zhuyin (`Zhb`); Komi (`Kom`); Korean · math, syllables (`Krm`); Korean · compatibility jamo (`Kor`); Corsican (`Cor`); Kurdish · Kurmanji (`Kmr`); Kurdish · Sorani (`Ckb`); Lao (`Lao`); Latvian (`Lav`); Lithuanian (`Lit`); Luxembourgish (`Lux`); Macedonian (`Mkd`); Malagasy (`Mlg`); Malay · Rumi (`Msa`); Malayalam (`Mal`); Maltese (`Mlt`); Māori (`Mri`); Marathi · Devanagari (`Mar`); Hill Mari (`Mrj`); Meadow Mari (`Mhr`); Mongolian · Cyrillic (`Mon`); German (`Deu`); Nepali · Devanagari (`Nep`); Dutch (`Nld`); Norwegian (`Nor`); Odia · Oriya (`Ori`); Occitan (`Oci`); Ossetian (`Oss`); Pali · transliteration (`Pli`); Punjabi · Gurmukhi (`Pan`); Persian (`Fas`); Polish (`Pol`); Portuguese (`Por`); Pashto (`Pas`); Romanian · legacy Ş Ţ (`Ron`); Russian (`Rus`); Northern Sámi (`Sme`); Sanskrit · Devanagari (`San`); Sanskrit · IAST (`Ias`); Serbian · Cyrillic (`Srp`); Serbian · Latin (`Srl`); Sindhi · Arabic script (`Snd`); Slovak (`Slk`); Slovenian (`Slv`); Somali · Latin (`Som`); Swahili (`Swa`); Tagalog (`Tgl`); Tajik (`Tgk`); Thai (`Tha`); Tamil (`Tam`); Tatar (`Tat`); Telugu (`Tel`); Tibetan · basic characters (`Tib`); Tuvan (`Tyv`); Turkish (`Tur`); Turkmen · Latin (`Tuk`); Udmurt (`Udm`); Uzbek · Cyrillic (`Uzb`); Uzbek · Latin (`Uzl`); Uyghur · Arabic script (`Uig`); Ukrainian (`Ukr`); Urdu (`Urd`); Faroese (`Fao`); Filipino (`Fil`); Finnish (`Fin`); French (`Fra`); Western Frisian (`Fry`); Khakas (`Kjh`); Hausa · Latin (`Hau`); Hindi · Devanagari (`Hin`); Croatian (`Hrv`); Czech (`Ces`); Chuvash (`Chv`); Swedish (`Swe`); Scottish Gaelic (`Gla`); Esperanto (`Esp`); Estonian (`Est`); Yakut (`Sah`); Japanese · basic kana (`Jpn`); Japanese · katakana (`Jpk`); Japanese · math, kanji (`Jpm`); Japanese · halfwidth katakana (`Jhw`); Japanese · hiragana (`Jph`).

</details>

This is **not a guarantee of unrestricted text support in 132 languages**. All selected styles must contain the profile's mandatory characters. Missing glyph outlines are not invented. Thousands of CJK characters cannot fit into a single Byte encoding. Arabic, Indic and other complex scripts require separate checks of joining, direction and diacritics. For specialist symbols you can prepare a custom set; building a new OTF still requires a license.

The **Word encoding** workflow, intended for wider addressing, remains under development for production use. In particular, MathType EPS output can lose the high byte. This guide focuses on the Byte workflow. If a combined language set is too large, create separate families under different names.

<a name="start"></a>

## Getting started and selecting a MathType installation

1. Download the complete program ZIP and extract it into a separate Windows folder, preserving its directory structure. The package contains MathTypeFontManager.exe and the data folder with mtcode_reference.sqlite. Do not copy only the EXE: the database must remain in the adjacent data folder. Python and an external converter are not required.
2. Run the manager. Windows may request UAC approval for system font and MathType configuration operations. Choose your interface language in the top-right corner.
3. Select an installed MathType from the top list. If necessary, click Select FontInfo… and browse to the installation's `Fonts\FontInfo.ini`. Do not select a sample INI from another font package instead of the working configuration.
4. You can inspect and create a font package first, then select the installed MathType when you are ready to register it.

<a name="connections"></a>

## Connections tab: managing MathType font registrations

<a name="fig-connections"></a>

![Fig. 1. Connections: existing families, ENC mappings, entry status and +/− buttons.](images/connections-en.webp)

*Fig. 1. Connections: existing families, ENC mappings, entry status and +/− buttons.*

The screenshot shows custom FontInfo.ini entries, not the complete list of Windows fonts. An entry can be enabled, disabled or affected by a configuration issue. If a font is missing, its entry remains visible: inspect the saved mapping and check the files.

| Control | Purpose |
| --- | --- |
| Open font… | Select one or more physical TTF, OTF, TTC or OTC files. For a collection, select the correct face. Automatic conversion supports verified TTF and OTF CFF1 outline formats; not every file with those extensions is suitable. |
| Open folder… | Find styles in the chosen folder without recursion and group them into families. |
| MathType list / Select FontInfo… | Choose the target installation and inspect its configuration. Check the path if several installations exist. |
| More… | Open a draft, refresh connections, restore FontInfo from a backup, or select the creation mode. Restoring the INI does not delete fonts or ENC files. |
| Section, Family, Styles | The FontN entry, internal family name and roles P (Regular), B (Bold), I (Italic) and BI (Bold Italic). |
| Show glyphs | Open the selected family and its mapping in the second tab. |
| + | Enable a saved entry after checking its encoding and the actual installed styles. Wait for the Connected notification. |
| − | Disable the custom FontInfo entry without uninstalling the font from Windows or deleting the ENC. |
| … | Context commands to show glyphs or copy the section/family name or FontInfo.ini path. |
| Encoding and ENC; Entry status; Coverage; Check; Windows | The encoding/file name, whether the entry is enabled, and glyph or diagnostic information. Checked on open does not mean that export succeeded; open the family to inspect it. |
| Русский / English | Switch the interface language. Your selection is remembered. |
| Status bar / Check for updates | Current operation messages and new-version checks. |

<a name="editor"></a>

## Font and encoding tab: inspecting and mapping glyphs

<a name="fig-encoding"></a>

![Fig. 2. Font and encoding. Monotype Corsiva is open in the screenshot; the Times New Roman workflow is the same.](images/encoding-en.webp)

*Fig. 2. Font and encoding. Monotype Corsiva is open in the screenshot; the Times New Roman workflow is the same.*

After opening a file, the manager reads its tables and displays physical glyph drawings rather than substituting an unrelated system font. It warns you when Byte addressing has not been verified. A red warning like the one in the illustration does not mean the font is damaged; a converted copy may be needed.

| Control | Purpose |
| --- | --- |
| Family and style | Switch between open families and their physical faces using the two selectors above the grid. Review every style you intend to use. |
| Close font | Close the current editor; follow the save prompt if there are pending changes. |
| Byte / Word | Select the creation mode. Keep Byte for this guide; Word is not yet recommended for production export. |
| Create OTF + ENC… | Build a new family with one shared encoding for the selected styles. Requires an MT-Script license. |
| Open ENC… | Import an existing encoding into the editor. Confirm replacement of the working mapping; the original files stay unchanged until you save. |
| Save ENC… | Preview and export a verified mapping to a separate file. FontInfo.ini is unchanged; existing files are not overwritten. |
| Save to FontInfo… / Update FontInfo… | Create a disabled entry for a new family or update an existing entry while preserving its enabled state. The manager saves the ENC alongside the working INI or reuses a matching map. It reports blocking issues when necessary. |
| Advanced | Reveal installation, manual glyph selection, draft and output-test commands. |
| All glyphs and positions / Search | Filter the grid and find a character by its symbol, Unicode, MTCode or name. |
| MTCode catalog… | Look up a character's meaning, code and description when the proposed mapping is ambiguous. |
| Details | Show or hide file, version, addressing and diagnostic information. |
| Coverage… | Inspect character availability in the font and mapping, and distinguish confirmed, unconfirmed and unavailable glyphs. It is not proof of correct MathType output. |

### Reading the glyph grid

| Column | Meaning |
| --- | --- |
| Glyph | A preview of the physical drawing. A space has no visible outline; the reserved .notdef glyph is not a normal character. |
| In ENC | Include an available position in the working encoding. Some glyphs have no valid Byte position. |
| Position | The address for the selected mapping or a Unicode address when inspecting native Unicode. |
| File Unicode | The Unicode value read from the source font. Do not change a character's meaning merely because another glyph looks similar. |
| MTCode / Confirm | Assign and manually confirm a character's meaning. Check ambiguous mappings against the catalog. |
| ENC description / Mapping | The textual description and mapping evidence, such as matched font data or the absence of an address. |
| Glyph ID | The drawing's identifier in the physical font file. |
| Output test / MTCode from Insert | Recorded evidence for the selected WMF/EPS scenario and the MTCode actually observed in Insert Symbol. |

A green outline means a confirmed result for the selected scenario, yellow means unconfirmed, and red means unavailable or a recorded failure. The counters beneath the grid show glyphs, positions, included/excluded entries and rows that need review. Windows GDI checks assist diagnosis, but even a complete GID match in Windows does not establish a correct MathType encoding or export.

<a name="times"></a>

## Step-by-step example: create a Times New Roman font for MathType

Suppose the body text of a journal uses Times New Roman and its equations need the same letterforms and a consistent encoding for Cyrillic and Latin characters. The example below uses the Russian Byte profile. The supplied screenshots show Monotype Corsiva; the controls and steps are identical for Times New Roman. They illustrate the interface, not a completed Times New Roman conversion.

### Step 1. Open the source family

Click Open font… and select the Times New Roman source files, for example `times.ttf`, `timesbd.ttf`, `timesi.ttf` and `timesbi.ttf` from your Windows installation, if those file names are present. You do not need to download fonts from the Internet. Select only the styles you need. Make sure you have permission to create modified copies of those particular fonts.

### Step 2. Choose a language and family name

On Font and encoding, leave Byte selected and click Create OTF + ENC…. The wizard opens when your license is valid and MTFileTools is available.

<a name="fig-wizard-language"></a>

![Fig. 3. Step 1: choose a language, styles and a new Windows family name.](images/wizard-language-en.webp)

*Fig. 3. Step 1: choose a language, styles and a new Windows family name.*

Enter `Russian` or `Rus` in Find a language and select the Russian profile. Keep the suggested new Windows family name or use a name such as `Times New RomanT_Rus`. Do not reuse the installed original Times New Roman name. Select Regular, Bold, Italic and Bold Italic or just the needed styles. Only Italic is shown in the Monotype Corsiva screenshot; the list depends on the selected source files.

### Step 3. Review the encoding

Click Review encoding. The wizard finds the shared characters across all selected styles, assigns bytes and MTCode values, and presents the resulting mapping.

<a name="fig-wizard-review"></a>

![Fig. 4. Step 2: review the shared mapping and confirm permission to create modified copies.](images/wizard-review-en.webp)

*Fig. 4. Step 2: review the shared mapping and confirm permission to create modified copies.*

The table displays the character, Unicode, Byte, MTCode, style availability and status. Select a row and choose a style on the right to inspect the original glyph and its codes. The screenshot shows a space, so the blank preview is expected. If a required character is missing, change the selected styles or profile; do not approve an unsuitable package. The Russian profile has up to 220 positions including ASCII; the final mapping can be shorter when optional characters are absent.

### Step 4. Create OTF and ENC files

When the map is ready, confirm that you have permission to create modified copies of the selected fonts, click Create OTF and ENC… and choose a parent folder. The wizard creates a new family subfolder. The source files are unchanged.

| Generated file | Purpose |
| --- | --- |
| An OTF for each selected style | A new Windows family containing source glyph drawings and the prepared Byte addressing. |
| One shared ENC | Byte-to-MTCode mapping for this package. Use the actual generated ENC rather than an unrelated encoding with a similar name. |
| Sample FontInfo.ini | A sample description for the new family. **Do not overwrite the working MathType FontInfo.ini with this sample**; you could lose other connections. |
| Missing_RU.txt (if generated) | Lists omitted characters. Check whether those characters are needed in your equations. |

### Step 5. Connect the family to MathType

1. The manager opens the generated package. Review the mapping, new family name and selected working `Fonts\FontInfo.ini`. If opening the package later, open its OTF files and, if necessary, use Open ENC….
2. Click Save to FontInfo… and confirm the change. After successful saving, the manager stores or reuses the ENC and adds a disabled entry. If Windows does not yet have the necessary files, install the generated OTFs using Install fonts… under Advanced. Investigate version conflicts rather than replacing a different font with the same name.
3. Open Connections, find the new family and click +. Wait for the green Connected notification. The Enable command in the editor, when available, performs the same checks.
4. Close and restart MathType. Use Style → Define to select the new family for the appropriate text and mathematical styles. Retain suitable separate fonts for Greek letters and mathematical symbols when necessary; do not blindly replace Symbol, Euclid Symbol or MT Extra with a text font.
5. In Edit → Insert Symbol, choose View by: Font and select the new family. Confirm the expected encoding and the Font position and MTCode of individual characters. Test keyboard input, saving and reopening an equation.
6. Save test equations as WMF and EPS and place them in the receiving application, for example InDesign. Verify both formats independently. Other workstations need the corresponding font files; MathTypeFontManager does not automatically embed fonts in EPS.

**Test string:** `АБВГДЕЁЖЗИЙКЛМНОПРСТУФХЦЧШЩЪЫЬЭЮЯ абвгдеёжзийклмнопрстуфхцчшщъыьэюя A B X x 123 + − =`. Check each generated style and distinguish Latin A from Cyrillic А. Test extra symbols only if they occur in the final ENC. Once the workflow passes verification, use the family in production equations. Rights to use and distribute derivative fonts are determined by the source font's license; the manager does not grant those rights.

<a name="manual"></a>

## Creating an encoding without automatically converting a font

This workflow is suitable when an existing physical font already has compatible Byte addresses. It is available without an MT-Script license. For example, open a registered family, review its ENC, correct verified mappings and save a new description.

1. Open the appropriate font or use Show glyphs on an existing family. Import an ENC into the editor if available, leaving the source file unchanged.
2. Review Position, File Unicode and MTCode and check availability in every required style. Consult the MTCode catalog for ambiguous mappings. If appropriate, enter the verified value from MathType Insert Symbol and select Confirm and In ENC.
3. Review the map and coverage. Export a separate ENC or save/update the FontInfo entry. A changed map should not silently overwrite an ENC shared by another family.
4. Install prepared fonts if necessary, enable the entry, restart MathType and verify an actual equation.

If the manager reports unverified Byte addressing, do not force arbitrary byte assignments onto a Unicode font. Prepare an appropriate converted OTF instead. Manually selecting glyphs to *create a new font* is a different operation that also requires a valid license.

<a name="advanced"></a>

## Advanced controls and testing font output

<a name="fig-advanced"></a>

![Fig. 5. Advanced mapping, installation, drafts and output checks.](images/advanced-en.webp)

*Fig. 5. Advanced mapping, installation, drafts and output checks.*

| Command | When to use it |
| --- | --- |
| Advanced / Collapse | Reveal or hide the additional tools. |
| Add styles… | Add physical files to an open family, such as a missing Bold Italic style. Review the shared encoding again. |
| Install fonts… | Install the prepared files in Windows. Unavailable when installation is unnecessary or unsuitable; observe permissions and version conflicts. |
| Select glyphs manually… | Create a new font with a custom character set, including selection by Glyph ID. Useful for specialist symbols. Requires an MT-Script license. |
| Save draft… | Save an unfinished map, source-file references and manual decisions. Use More… to open it later. This does not write FontInfo. |
| Record MathType test | Record the result of an actual test of the selected configuration. Enabled when its requirements are satisfied. |
| Addressing / WMF or EPS | Choose how to inspect glyph addresses and which output format is being tested. WMF and EPS evidence is tracked separately. |
| Test glyph… | Record the result of a real test for the selected glyph and scenario. A positive confirmation requires observations from Insert Symbol. |
| Test output… | Record a family-level test based on an actual file saved by MathType. This is not automatic visual equation comparison. |
| Test setup… | Define the verification scenario: how the character is entered, style, export from MathType or Word, and receiving application. Evidence from one route does not automatically apply to another. |
| MTCode from MathType… | Record an actual MTCode observed in Insert Symbol for an eligible mapping. It does not automatically replace Unicode. |
| Compare byte… | Diagnose addressing by entering a hexadecimal position from 00 to FF and comparing methods of addressing the glyph. This is an inspection tool, not a file repair command. |

Read the diagnostics below the grid and the notices when editing FontInfo. The manager checks file consistency, leaves source fonts unchanged and creates backups when saving configuration. To undo a FontInfo change, use More… → Restore FontInfo and check the selected backup carefully. Restart MathType after changing its configuration. Installed fonts and ENC files are not deleted when restoring the INI.

<a name="license"></a>

## Licensing, installation and automatic updates

**Registered MT-Script users with a valid license** can use automatic OTF + ENC creation, language profiles, manual new-font construction and the other tools. Other users can inspect and diagnose fonts, edit existing ENC mappings, configure FontInfo, save drafts, install prepared fonts and update the manager.

The license is checked through MTFileTools on the same computer and in the same Windows session. A missing-license notice at startup does not prohibit ordinary work with existing files. To create a new font, start MTFileTools and verify your MT-Script registration/license status. After resolving the issue, click Create OTF + ENC… again; the manager does not need to be restarted. The wizard checks the license again before the final build.

For licensing information see the [MT-Script purchase page](https://mtscript.ru/mtscript/buy/en). MathTypeFontManager is an independent companion application; licenses for MathType, Windows, Adobe InDesign and source fonts are separate.

### Updating MathTypeFontManager

Check for updates is at the bottom right. The manager checks in the background at startup when the previous check is due, and approximately every 24 hours when the window is idle. Manual checks are available immediately. When a new release is found, its version, date and release notes appear and the button changes to Update.

Click Update to authorize installation. If unsaved maps remain, choose to save drafts, close without saving or cancel. After the application exits, the updater replaces the EXE and the data folder with all files from the update package. It keeps the previous EXE and data folder together, checks that the new package starts, and attempts to restore the previous package if installation fails. Update events are logged. For a manual installation, also use the complete ZIP with its matching database and close the application before replacing files.

### Troubleshooting

- The wizard will not open: check your MT-Script license, MTFileTools availability and `data\mtcode_reference.sqlite`.
- Save buttons are disabled: select an appropriate family, verified Byte profile and valid positions, and review the mapping.
- A mandatory character is missing: select source styles with the required glyph or another suitable profile/set. Do not substitute a visually similar character.
- MathType cannot see the newly connected font: check installation of the exact generated family, the FontInfo entry and restart MathType.
- MathType looks correct but InDesign does not: check EPS and WMF independently, the font on the receiving computer, format support and WIRIS recommendations. Use PDF as a workaround when necessary.

MathTypeFontManager does not distribute commercial fonts and does not replace MathType. Users choose lawfully used source files and verify the results in their MathType version and publishing workflow.

[Back to the MathTypeFontManager download](#mathtypefontmanager-download)

## Website and support

[Current product page and download](https://mtscript.ru/documents/item/en/mathtypefontmanager) · [YouTube](https://www.youtube.com/@mt-script) · [mt-script organization](https://github.com/mt-script).

This is a documentation repository. Download the application from the website; application source code is not published here.
