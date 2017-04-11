Welcome to the ChordSheetGenerator wiki!

They say that necessity is the mother of invention, and that is definitely the case with Chord Sheet Generator.  I had made the decision to switch to Linux, and after getting everything setup (including all of our favorite games and applications), I then made the discovery that I was missing something: an application to create good chord sheets.  The application I had been using would not work in Wine, and I was not able to find a suitable alternative in Linux with the features and ease of use I was looking for.

![Main Screenshot](https://cloud.githubusercontent.com/assets/24978363/24891146/2436b210-1e31-11e7-905f-1aadef74f2bd.png)

Key features:
* Easily create and manipulate chord sheets with a real-time rendering of the printer view so you know exactly how it will appear on the printed page.
* Uses standard [ChordPro](http://www.chordpro.org/) elements to define chord associations with lyrics and some basic song components (more support to come as I have time).
* Transpose the chords up or down for either the entire song or the selected text (to add a key change to the last verse, for example).
* Automatically add spaces or split long words (with a dash) to ensure there is enough room to display long chords.
* Allow customization of the fonts and layout of the chord sheet.
* Have a text-only view to allow for generation of lyric sheets without the chords.

![Settings Screen](https://cloud.githubusercontent.com/assets/24978363/24890939/ebd92930-1e2f-11e7-823b-9f2e6680e694.png)

I use this application frequently to create chord sheets to use in church and other music venues.  I want to share this application freely with others in the hope that they might also find it helpful, and I am open to additional ideas or assistance.  The application is written in C# using the GDK libraries in MonoDevelop, so it can be ported to multiple operating systems.

Features to add:
* Full support of the ChordPro format including tabs, in-line font settings, and columns.
* Spell checking
* Find/Replace functionality.
* Installation packages for as many operating systems as possible.


