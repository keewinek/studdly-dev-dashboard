# Bundled fonts

- **Figtree** (`Figtree-VariableFont_wght.ttf`) — primary UI font. Do not replace.
- **Noto Sans** (Cyrillic subset) — `fontFamilyFallback` only. Figtree has no Cyrillic, and Samsung system fonts often omit Ukrainian letters such as **ї** (the 5th letter of «Українська»), which then show as tofu squares.

Noto Sans files are subset to Cyrillic (U+0400–U+052F) at weights 400 / 500 / 600 and licensed under the SIL Open Font License (see `OFL-NotoSans.txt`).

`assets/print/Figtree-*.ttf` are fixed weights (400, 700, 800) cut from the variable Figtree: a PDF can only use the default weight of a variable font. Made with `fonttools varLib.instancer Figtree-VariableFont_wght.ttf wght=700 --static --update-name-table`.
