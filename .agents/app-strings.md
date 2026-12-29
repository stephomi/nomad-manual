# App translation issues

Found in `../nomad-translation/locales/*.strings` during the manual syncs, by the AI translators: a
native speaker hasn't confirmed them. The manual shows the app's labels, so fixing one here means
updating the matching locale pages (search them for the old label). Clear mistakes (wrong meanings,
typos) are fixed as they are found; what stays here is inconsistent or debatable wording.

## Several locales

- `menu.shortcuts` and `menu.bindings` share one translation in fr, es, pt (Raccourcis / Atajos /
  Atalhos).
- "Sharp border" has several translations inside one locale (`tool.smooth.group`,
  `topology.voxel.groupBorders`, `extract.polish.sharp`): fr, cs, pl, th, zh-hans, zh-hant.
- No translation anywhere: `Log events`, `Overall Subdivision`, `(All)`, `Maximize`,
  `Preset...`, `Fix...`.

## Per locale

- ar: Cursor and Indicator both "المؤشر"; two words for Intensity; `curve.shift` is the same word as
  Offset.
- de: "Ebene" for both layer and symmetry plane; `tool.layer` "Ebene" vs the Layers menu "Layer";
  `material.roughness` "Matt" vs "Rauheit" in the paint override.
- es: "Multiresolución" vs "multirresolución"; `file.import.mergeLayers` "Combinar" vs "Fusionar".
- he: Repeater "שכפול" (duplication); `topology.remesh` still English.
- hi: Add and Join both "जोड़ें"; mask both मास्क and मुखौटा; texture spelled two ways.
- id: mask is "Topeng", "Masker" or "Mask" depending on the screen; Relax "Santai", Quads
  "Empat Sisi".
- it: Offset and Displacement both "Spostamento"; Falloff has two translations.
- ms: vertex both "verteks" and "bucu"; Smooth both Lancar and Licin, Move both Alih and Gerak.
- pl: Lathe Focus "Ostrość" is lens focus.
- ru: "Синхронизация клавиши" (Sync shortcut) reads oddly.
- sv: "Rymd" (Space) and "Slö repsstabilisator" read oddly; two words for falloff
  (Avtoning/Avmattning) and remesh (Remesha/Omnäta).
- th: project is "โครงการ" or "โปรเจกต์".
- tr: pivot "Eksen" is also axis; Shape is "Biçim" or "Şekil".
- vi: falloff mixed (Giảm dần / độ rơi); turntable is "Đĩa xoay" or "Bàn xoay".
