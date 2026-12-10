# XD Import – Support

**XD Import** is a **free Figma plugin with no artboard limit**. It opens Adobe XD files (`.xd`) directly in Figma and turns them into editable Figma layers, locally and without any upload. This repository is only for **bug reports, questions and feature requests**. The plugin's source code is not public.

➡️ **[Report a bug](../../issues/new?template=bug_report.yml)** · **[Suggest a feature](../../issues/new?template=feature_request.yml)** · **[Browse existing issues](../../issues)**

> Deutsch? Gern – Issues dürfen auch auf Deutsch geschrieben werden. Kurzfassung [unten](#deutsch).

## What the plugin does

- Artboards become frames, in the same arrangement as in XD; elements outside artboards keep their position
- Shapes, paths, boolean shapes, fills (solid, gradients, images) and strokes
- Text with font, size, line height, letter spacing, alignment, mixed formatting and hyperlinks
- Groups, masks, opacity, blend modes, shadows and blurs, layout grids
- Export marks as export settings (PNG 1x and 2x)
- Document assets as color, text and paint styles, linked to matching layers
- Optional: components as real Figma components, states as variants, instances with overrides
- Optional: prototype interactions – taps, hovers, timers, overlays, transitions, flows, fixed elements
- Optional: stacks, padding and repeat grids as auto layout, only where every layer stays exactly in place
- Several files at once, each on its own page; large files (hundreds of MB) work too

## Before you report a bug

1. Check the [known limitations](#known-limitations) below.
2. Search the [existing issues](../../issues?q=is%3Aissue) – maybe someone already reported it.
3. Make sure you are using the latest version of the plugin (Figma updates plugins automatically, a restart of Figma helps).

## How to report a bug

Open a [bug report](../../issues/new?template=bug_report.yml) and include the **diagnostic report**:

1. Run the import as usual.
2. When the import has finished, click **Copy report** at the bottom of the plugin window (German UI: **Bericht kopieren**).
3. Paste it into the "Diagnostic report" field of the bug report.

The report contains the plugin version, your import options, counts (artboards, layers, styles, components) and the **file name and layer/component names** involved in problems. It contains no images and no text content. Look over it before posting and replace any names you don't want to make public.

If the import stops with an error and there is no "Copy report" button, copy the error message from the plugin window instead.

Screenshots help a lot: one from XD and one of the same spot in Figma.

### ⚠️ Please do not upload your XD files here

Issues in this repository are **public**. Do not attach confidential `.xd` files, client work or screenshots with sensitive content. If a problem can only be reproduced with your file, try to rebuild it in a small, neutral test file (a few shapes or text are usually enough) and attach that instead.

## Known limitations

- **Cloud documents** have to be saved as a local `.xd` file in XD first (File → Save As… → "On Your Computer").
- **Missing fonts** can't be placed in Figma. They are replaced by a font of your choice and listed after the import.
- **Images larger than 4096 px** are scaled down to 4096 px, the largest size Figma accepts.
- **Prototypes:** some triggers, actions and easings have no Figma counterpart and are skipped or mapped to the closest one. Overlays open at Figma's default position unless the frame is set to "Manual" (plugins can't set it). Fixed elements are only made fixed where that doesn't change the layer order. Everything affected is listed in the notes after the import.
- **Auto layout** is only applied where it keeps every layer exactly in place (e.g. equal gaps). Other stacks stay groups with constraints and are listed in the notes.
- **Components** (optional): Figma doesn't allow moving layers or changing vector paths inside an instance. Instances that can't be reproduced exactly are imported as groups and counted at the end of the import.
- **Export marks:** XD doesn't store a format, so PNG 1x and 2x (XD's default) are used.
- **Text styles** are only linked to texts whose properties match exactly, so nothing shifts.
- **Blurs** are approximated.

## Privacy

The plugin runs entirely inside Figma. It has **no network access** (declared in its manifest and enforced by Figma), sends no data anywhere and collects no analytics. Your XD file never leaves your computer.

## Deutsch

**XD Import** ist ein kostenloses Figma-Plugin ohne Artboard-Limit, das Adobe-XD-Dateien direkt in Figma öffnet – inklusive Prototyp-Interaktionen, Komponenten, Styles und Auto Layout. Dieses Repository ist nur für Fehlermeldungen, Fragen und Wünsche da, der Quellcode ist nicht öffentlich.

- **Fehler melden:** [Bug-Report öffnen](../../issues/new?template=bug_report.yml), nach dem Import im Plugin-Fenster auf **Bericht kopieren** klicken und den Bericht einfügen. Er enthält Zahlen sowie Datei- und Ebenennamen, aber keine Bilder oder Texte. Vor dem Absenden kurz durchsehen.
- **Bitte keine vertraulichen XD-Dateien hochladen:** Issues sind öffentlich. Lieber das Problem in einer kleinen, neutralen Testdatei nachbauen.
- **Grenzen:** Cloud-Dokumente erst lokal speichern, fehlende Schriften werden ersetzt, Bilder über 4096 px verkleinert. Was sich nicht exakt übertragen lässt (z. B. manche Übergänge oder Overlay-Positionen), steht nach dem Import in den Hinweisen.
- **Datenschutz:** Das Plugin hat keinen Netzwerkzugriff und sendet keine Daten.

---

Adobe and Adobe XD are trademarks of Adobe Inc. This plugin is not affiliated with or endorsed by Adobe or Figma.
