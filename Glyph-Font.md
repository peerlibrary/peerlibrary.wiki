For icons in the user interface we are using a font with vector glyphs.

The font is generated out of multiple glyphs from multiple fonts on [Fontello](http://fontello.com).

Fontello prepares:
* 4 font files which go into `/public/fonts/`
* the main css file which goes to `/client/css/lib/glyph.css` (we don't import IE variants)
* a `config.json` file which is renamed to `glyph.json` and placed into `/client/css/lib/` as well.
* a `LICENSE.txt` file which is renamed to `glyph-license.txt` and placed into `/client/css/lib/`.

Adding new glyphs to the font
-----------------------------

1. Go to [fontello.com](http://fontello.com), in the toolbar click the wrench icon and select the Import menu option. Load the `glyph.json` file.
2. Search fontello.com for new glyphs you want to download. Make sure the existing glyphs are included (the button Download webfont will tell you the number of glyphs in the font).
3. Download the webfont and replace the files in `/public/fonts` and `/client/css/lib` as described above.
4. Replace paths in `glyph.css` from `../font/glyph.*` to `/fonts/glyph.*`.