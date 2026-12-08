Bellota & Bellota Text font families
==============================
![Bellota and Bellota Text](documentation/article/cover.png)

Bellota is a low-contrast sans serif superfamily that is just cute enough. Its two members share the same bones and play different parts: **Bellota** is the display face, with ornamented letterforms for headlines and branding, and **Bellota Text** is its quieter companion, with simpler shapes for longer reading.

They come in nine weights, from Thin to Black, each with a matching italic, and are available as variable fonts with a weight axis.

The fonts support a wide range of Latin-script languages, including Vietnamese and Yoruba, and Cyrillic, including Tajik and Uzbek.

Designed by Kemie Guaida, Bellota is based on [Snippet](https://fonts.google.com/specimen/Snippet) by [Gesine Todt](http://www.gesine-todt.de). *Bellota* is the Spanish word for acorn.

## OpenType features
* Swash capitals (Bellota only): Swash, or Stylistic Set 2
* Discretionary ligatures

![A Bellota headline with a paragraph in Bellota Text](documentation/article/text.png)
![Nine weights of Bellota and Bellota Text](documentation/article/styles.png)
![Words set in Latin and Cyrillic](documentation/article/words.png)

# License	  
The **Bellota Family** is licensed under the [SIL Open Font License Version 1.1](http://scripts.sil.org/OFL). The Open Font License is a free software license, and as such permits the fonts to be used, modified, and distributed freely (so long as the resulting fonts remain under the Open Font License). 

In other words, you are free to use it for any purpose, commercial included.

If you remix or modify the font, I'd love to hear about it!.

# Build
The fonts are built from the `.glyphs` sources with [gftools builder](https://github.com/googlefonts/gftools):

```sh
./build.sh        # creates a virtualenv from requirements.txt on first run
./build.sh --qa   # same, then runs fontbakery (needs fontbakery installed)
```

Output, one folder per family (`fonts/bellota/` and `fonts/bellotatext/`), each with `variable/` (variable fonts), `ttf/` (statics, autohinted) and `webfonts/` (woff2).

Bellota Text is defined by the custom parameters of the instances in the Glyphs files (*Rename Glyphs*, *Decompose Glyphs*, *Remove Glyphs*, *Remove Features*), which glyphsLib ignores ([google/fonts#8239](https://github.com/google/fonts/issues/8239)). The build applies them itself:

1. `sources/scripts/prepare_sources.py` reads every *Variable Font Setting* of the `.glyphs` files and writes one designspace per family/style in `sources/build/`, with *Decompose Glyphs* and *Rename Glyphs* applied the way Glyphs.app does (composites are re-aligned, corner components and the stroked `.notdef` are expanded).
2. `gftools builder sources/config.yaml` builds the fonts. Its `postCompile` step runs `sources/scripts/postcompile.py`, which applies *Remove Glyphs* and *Remove Features* to each compiled font.

The `.glyphs` files remain the only sources: edit the instance custom parameters in Glyphs.app and run `./build.sh` again. Check the `WARNING` lines of the pre-build step, they point at problems in the sources.


# Changelog
## v5.006, Dec 2026
+ Added Tajik and Uzbek Cyrillic letters (Ғ ғ Қ қ Ҳ ҳ) and the vertical line below used in Yoruba
+ New Stylistic Set 3: alternate ampersand
+ Looser italic spacing, and spacing and kerning fixes
+ Fixed accent positioning
+ Revised currency signs and cleaned up outlines
+ New build process with gftools builder (Emma Marichal)

The full history is in [FONTLOG.TXT](FONTLOG.TXT).

# Questions? Comments?
The font was made and is maintained by [Kemie Guaida](https://www.letradora.com). 

To contribute, or if you have questions or suggestions, [open an issue](https://github.com/kemie/Bellota-Font/issues) here on GitHub, email [hi@letradora.com](mailto:hi@letradora.com), or ping me via Instagram [@kemie](https://www.instagram.com/kemieg/)