# Third-party notices

Salah Bar is "all rights reserved" (see [LICENSE](LICENSE)), except for the
components below, which keep their own licenses and owners.

## Sparkle (auto-updates)
Copyright (c) 2006–2013 Andy Matuschak and the Sparkle Project contributors.
MIT License: https://github.com/sparkle-project/Sparkle/blob/2.x/LICENSE
(version 2.10.0, Mac only).

## libwebp (stickers, iPhone and iPad)
Sticker packs for WhatsApp and Telegram must be WebP images, which Apple's
ImageIO cannot write, so the iPhone app encodes them with **libwebp** 1.6.0,
Copyright (c) 2010 Google Inc., through the
[SDWebImage/libwebp-Xcode](https://github.com/SDWebImage/libwebp-Xcode) Swift
package. libwebp is used under the **BSD 3-Clause License**
(https://chromium.googlesource.com/webm/libwebp/+/HEAD/COPYING):
redistribution with the copyright notice and this disclaimer is permitted;
it is provided "as is" without warranty, and neither Google's name nor its
contributors' may be used to endorse products derived from it.

## AppAuth (Sync with Google Drive)
Signing in with Google for *Sync with Google Drive* (OAuth 2 with PKCE) uses
[AppAuth for iOS and macOS](https://github.com/openid/AppAuth-iOS) 3.0.0,
Copyright 2015 The AppAuth Authors and Google Inc., under the **Apache
License 2.0** (https://www.apache.org/licenses/LICENSE-2.0): it may be used
and redistributed with this notice, and is provided "as is", without
warranties or conditions of any kind.

## Prayer-time calculation
Since 2.8.0 Salah Bar computes the sun's position with its own code, written
from the U.S. Naval Observatory's public-domain "Approximate Solar
Coordinates" (https://aa.usno.navy.mil/faq/sun_approx).

Versions 2.0.0 to 2.7.3 instead used `SolarModel.swift`, a Swift port of the
astronomical algorithm of **PrayTimes.js**, Copyright (c) 2007–2011
PrayTimes.org (Hamid Zarrabi-Zadeh). As a derived work it is licensed under
the **GNU Lesser General Public License v3.0**
(https://www.gnu.org/licenses/lgpl-3.0.html), and its source stays published in
[`third-party/SolarModel-2.0-2.7.3.swift`](third-party/SolarModel-2.0-2.7.3.swift)
for those versions.

## The Quran text
The Arabic of the Quranic quotes added in Salah Bar, and the full Quran text
shown in the Quran player's Hifz (memorisation) mode
(`app/SalahBar/Resources/quran-text.json`, made by `scripts/gen-quran-text.py`),
is from the **Tanzil Quran Text** (quran-simple, version 1.1),
Copyright (c) 2007–2026 Tanzil Project, https://tanzil.net, licensed under
Creative Commons Attribution 3.0 and used verbatim under its terms of use:
the text is not changed, its source is credited with a link to tanzil.net in
the Hifz view ("Text: Tanzil.net"), and Tanzil's copyright notice is kept in
the bundled file. Ayah timings for Hifz mode come from mp3quran.net's API,
and ayah-by-ayah audio from EveryAyah.com (see below).

The floating Mushaf shows the **Tanzil Quran Text** in the Uthmani script
(quran-uthmani, version 1.1; `app/SalahBar/Resources/quran-uthmani.json`, made by
`scripts/gen-quran-text.py --uthmani`) under the same terms: verbatim, with
Tanzil's copyright notice in the file.

On the iPhone and iPad, the Uthmani style sets the Madani pages line by line as in the
15-line Madani mushaf (King Fahd Complex, 1405 H): where each line ends
(`app/SalahBar/Resources/mushaf-lines.json`, made by `scripts/gen-mushaf-lines.py`) is from
Noureddin's **Quran Pages** data (https://github.com/noureddin/quran-pages), dedicated to the
public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/); pages 1 and 2
and twelve lines where that print differs were set by hand to the Madani print. Only the line
ends are used, never its page images; the text is still Tanzil's, verbatim.

The floating Mushaf's printed styles show page images and their ayah positions
from **Quran for Android** (https://github.com/quran/quran_android; files.quran.app):
the **Madani** pages, the **Mushaf al-Shamarly** (contributed to that project by
Waleed Ibrahim) and the **IndoPak** mushaf (which that project uses with permission
of SHL Info Systems). They are downloaded only when a style is used, never bundled,
and not covered by Salah Bar's license. No license is published for these images.

The **Madani 1441** style shows the Madani mushaf's 1441 AH print (Hafs) from the digital copy
the **King Fahd Glorious Qur'an Printing Complex** publishes on its own site
(https://qurancomplex.gov.sa/mushaf-printing, `1441-mushaf-hafs-ai.zip`), used with the
Complex's permission: each page's text block is drawn from that copy without any change
(`scripts/gen-madani-1441.py`, which also works out where each ayah is), downloaded only when
the style is used and never bundled. The mushaf and its handwriting belong to the Complex, which
keeps all rights in them; they are shown free of charge, may not be used for any commercial
purpose or income, and are not covered by Salah Bar's license.

Where each page of the Madani mushaf begins, for the daily wird
(`QuranPagesGenerated.swift`, made by `scripts/gen-quran-pages.py`), is from
Tanzil's **Quran Metadata** (version 1.0), Copyright (C) 2008–2009 Tanzil.info,
licensed under Creative Commons Attribution 3.0.

The **Turkish** text style uses the page breaks of the **Diyanet İşleri Başkanlığı**
mushaf (ayet berkenar, 605 pages), read from https://kuran.diyanet.gov.tr/mushaf:
only which ayah begins each page (`data/turkish-mushaf-pages.json`, made into
`TurkishPagesGenerated.swift` by `scripts/gen-turkish-pages.py`). No text or images
from that mushaf are used; the text is Tanzil's Uthmani text, in Amiri Quran.

## The Amiri font

The hadith on the welcome tour and in Settings is set in
[Amiri](https://github.com/aliftype/amiri) 1.000 by Khaled Hosny, bundled
unmodified (`Amiri-Bold.ttf`, `Amiri-Regular.ttf`, and `AmiriQuran.ttf` for the
floating Mushaf) under the
[SIL Open Font License 1.1](https://openfontlicense.org); its licence text ships
with the app as `Amiri-OFL.txt`.

## Share-card fonts (iPhone, iPad, Android)

Share cards can also set the Arabic in these fonts, bundled unmodified from
[Google Fonts](https://github.com/google/fonts) under the
[SIL Open Font License 1.1](https://openfontlicense.org); each licence text ships
beside its font (`<family>-OFL.txt`):
[Scheherazade New](https://software.sil.org/scheherazade/) (SIL International),
[Noto Naskh Arabic](https://notofonts.github.io/) and
[Noto Nastaliq Urdu](https://notofonts.github.io/) (The Noto Project Authors),
[Aref Ruqaa](https://github.com/aliftype/aref-ruqaa) (Khaled Hosny, Abdullah Aref),
[Reem Kufi](https://github.com/aliftype/reem-kufi) (Khaled Hosny, Santiago Orozco),
[El Messiri](https://github.com/Jovanny-Lemonad/El-Messiri) (Jovanny Lemonad, Mohamed Gaber).

## Calligraphy widget fonts (iPhone, iPad, Mac)

The Calligraphy widget draws the prayer's name in Aref Ruqaa, El Messiri and
Amiri (above) and in two more fonts, bundled unmodified from
[Google Fonts](https://github.com/google/fonts) under the
[SIL Open Font License 1.1](https://openfontlicense.org); each licence text ships
with the widget:
[Gulzar](https://github.com/googlefonts/gulzar) (The Gulzar Project Authors) and
[Galada](https://github.com/googlefonts/galada) (Jeremie Hornus, Yoann Minet,
Juan Bruce; Pablo Impallari; Alexei Vanyashin).

Its Thuluth is Apple's Diwan Thuluth (Diwan Software Ltd.), used from the
system and not bundled.

## The Sign in with Google button

The Sign in with Google button follows Google's
[branding guidelines](https://developers.google.com/identity/branding-guidelines).
Its "G" (`google-g.png`) is taken from Google's
[sign-in button kit](https://developers.google.com/static/identity/images/signin-assets.zip)
without changes to its shape, colours or size. Google and the Google "G" logo are
trademarks of Google LLC, used here only to show that you sign in with your Google
account. The button's text is set in [Google Sans](https://github.com/googlefonts/googlesans)
(Copyright 2025 The Google Sans Project Authors) under the
[SIL Open Font License 1.1](https://openfontlicense.org). `GoogleSans-Medium.ttf` is
its Medium instance, cut down to the button's characters. The licence text ships
beside it as `GoogleSans-OFL.txt`.

## The Dhikr tab's hands (🤲)

The Dhikr tab's icon is the "palms up together" emoji (U+1F932) from
[Noto Emoji](https://github.com/google/fonts/tree/main/ofl/notoemoji), weight 600,
Copyright 2013 Google LLC, under the
[SIL Open Font License 1.1](https://openfontlicense.org): its outline taken
unchanged from the font, as a vector image (`DuaHands` in the iPhone app: the
Duas section's header, the welcome tour and CarPlay's Duas tab). The Dhikr tab's
own icon, a figure kneeling in dua on a prayer mat, is Salah Bar's own drawing.

## Translations
English quotes use **Sahih International**; Turkish quotes use the
**Diyanet İşleri Başkanlığı** translation. These belong to their publishers.

The Mushaf's **translations and tafsirs** (Settings → Quran → Translations and
Tafsir) come from **Quran for Android**'s list (https://android.quran.com, the
same project as the printed pages): each is a database of one translation or
tafsir, downloaded only when it's chosen, never bundled, and not covered by Salah
Bar's license. They belong to their translators and publishers, whose names are
shown under the text.

## The hadith on the share cards and stickers (iPhone and iPad)
The 45 hadith the share cards offer (`app/Packages/SalahCore/Hadith/catalog.json`,
made into `HadithGenerated.swift` by `scripts/gen-hadith.py`) are the Arabic
texts of **Sahih al-Bukhari** (14), **Sahih Muslim** (30), **Jami' at-Tirmidhi** (9),
**Sunan Abi Dawud** (3), **Sunan Ibn Majah** (2) and **Musnad Ahmad** (1), many of
them in **an-Nawawi's Forty**, checked word for word against the standard
editions (Muslim in Fuad Abd al-Baqi's numbering), each shown with its
collection and number. The hadith texts are in the public domain. Their
meanings in all twelve languages were translated for Salah Bar. The sticker
packs quote the same way: the visit to the sick (al-Bukhari 3616), the farewell
(Ibn Majah 2825), the traveller's provision (at-Tirmidhi 3444) and the wedding
wish (Abu Dawud 2130); the rest are common greetings and dhikr as they are said.

The **For sisters** content (`app/Packages/SalahCore/Sisters/catalog.json`: 20
ayat, 20 hadith and 15 duas) uses the Tanzil Quran Text above, hadith Arabic
checked against the collections (the Arabic editions of
[fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api)) and duas
from Hisn al-Muslim (below), with meanings translated for Salah Bar.

## The hadith library (More → Hadith)
Downloaded on demand from this project's `hadith-data` release, built by
`scripts/hadith/build.py`; nothing is bundled.

- **Selected hadith by topic**: [HadeethEnc.com](https://hadeethenc.com), the
  Encyclopedia of Translated Prophetic Hadiths (Rowad Translation Center with
  IslamHouse), from its per-language CSV files and its categories API. Its terms
  allow storing the content for offline use and ask that the translated text be
  kept unchanged, that HadeethEnc.com be credited and its version shown, and that
  no inappropriate ads be shown with it. The app shows the texts as published,
  credits HadeethEnc.com with each language's version, and has no ads.
- **The collections** (al-Bukhari, Muslim, Abu Dawud, at-Tirmidhi, an-Nasa'i,
  Ibn Majah, the Muwatta, and the Forties of an-Nawawi, the Qudsi and
  ad-Dehlawi), their books, the graders' verdicts (al-Albani, Shuaib al-Arna'ut,
  Zubair Ali Zai, Ahmad Shakir, Muhammad Muhyi al-Din Abd al-Hamid and others)
  and their translations: [fawazahmed0/hadith-api](https://github.com/fawazahmed0/hadith-api)
  (The Unlicense). The Arabic texts are in the public domain. The translations
  were gathered by that project from the sources listed in its
  [References.md](https://github.com/fawazahmed0/hadith-api/blob/1/References.md)
  (for example Muhsin Khan's English al-Bukhari and Abdul Hamid Siddiqui's
  English Muslim); their translators keep their rights, and any edition can be
  withdrawn from the release at a rights holder's request.

## The Islamic library's open books (More → Library)
Downloaded on demand from this project's `library-data` release, built by
`scripts/library/build.py book` from the configs in `scripts/library/books/`;
nothing is bundled. Each book file names its source, licence and the changes
made in its `source` header, and the reader shows its credit line.

- **Arabic classics** (an-Nawawi's *Riyad as-Salihin*, *al-Adhkar* and
  *at-Tibyan*; Ibn Ata'illah's *al-Hikam*; at-Tirmidhi's *ash-Shama'il*; Ibn
  Qudama's *Mukhtasar Minhaj al-Qasidin*; at-Tahawi's creed; Ibn Hisham's
  *Sira*; Ibn Kathir's *Qisas al-Anbiya*): the
  [OpenITI corpus](https://openiti.org), release 2025.1.9
  ([github.com/OpenITI/RELEASE](https://github.com/OpenITI/RELEASE/tree/v2025.1.9)),
  © the KITAB and OpenITI projects, licensed
  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Each
  book names the printed edition its text follows. Converted from OpenITI
  mARkdown for Salah Bar (headings and print pages kept; metadata, milestones
  and markup removed; Quran quotations set between ﴿ ﴾; a modern editor's
  preface left out). The converted files are under the same licence, and are
  offered free of charge, without ads.
- **Rumi's *Masnavi I Ma'navi*** in E. H. Whinfield's abridged English (1898,
  public domain), as transcribed by Wikisource's contributors
  ([en.wikisource.org](https://en.wikisource.org/wiki/Masnavi_I_Ma%27navi)),
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); converted
  from Wikisource's HTML for Salah Bar (navigation and edit links removed), and
  under the same licence.
- ***The Confessions of al-Ghazzali***, translated by Claud Field (John Murray,
  1909): in the public domain.
- **Turkish classics of faith** (Süleyman Çelebi's *Mevlid-i Şerif*, poems of
  Yunus Emre and Mehmed Âkif Ersoy, hymns and prayers by Ahmed Yesevî, Eşrefoğlu
  Rûmî, Fuzûlî, Niyâzî-i Mısrî, Abdülahad Nûrî, Erzurumlu İbrahim Hakkı, Sultan
  Selim III (İlhâmî), Sâmî and Ziya Paşa, and two folk hymns; all in the public
  domain), as transcribed by Vikikaynak's contributors
  ([tr.wikisource.org](https://tr.wikisource.org)),
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each book file
  lists the pages and revisions it was made from. Converted from the pages'
  wikitext for Salah Bar (page headers, notices, categories and links removed;
  the editor's verse numbers dropped from the *Su Kasidesi*; a few typing errors
  in the *Mevlid* corrected, each listed in the book file), and under the same
  licence.
- ***Fī Ẓilāl al-Qurʾān*** (*In the Shade of the Qur'an*) by Sayyid Qutb (d. 1966),
  in Dar al-Shurūq's edition, as typed by
  [libarabia](https://github.com/libarabia/qutb-fi_zilal_alquran) (no licence
  stated). The work has been in the public domain in Egypt, its country of
  origin, since 2017 (Law 82/2002, art. 160: the author's life + 50 years).
  Converted for Salah Bar: the text, headings, print pages and footnotes kept;
  Muhammad Qutb's foreword, title pages, the notes where one part ends and the
  next begins, and the contents lists removed.
- **Tafsir translations from [QuranEnc.com](https://quranenc.com)**, republished
  unchanged under its terms (credited, with the version, kept up to date):
  al-Saʿdī's *Taysīr al-Karīm al-Raḥmān* in Urdu, Turkish, Persian, Indonesian
  and Russian (version 1.0.0), and *al-Mukhtaṣar fī Tafsīr al-Qurʾān al-Karīm*
  by the Tafsir Center for Quranic Studies in its Arabic original and in Turkish,
  Persian, Indonesian, French, Spanish, Russian and Bengali (QuranEnc gives it no
  version number; the translations downloaded 7 December 2026, the Arabic 8
  December 2026). Laid out for the reader only: surahs as chapters,
  passages as sections.
- ***The Messenger of Islam, Muhammad ﷺ*** by Prof. Muhammad ibn Abdullah
  al-Suhaym, in Turkish, English, Urdu, Persian, Indonesian, Malay, German,
  French, Spanish, Russian and Bengali, from [IslamHouse.com](https://islamhouse.com),
  which publishes it free for anyone to read and share and states no reuse terms
  (translations by Rowad Translation Center where IslamHouse names a translator).
  Each book file names its IslamHouse page and Word file. Converted from the Word
  files for Salah Bar (title page, images and contents list removed); the words
  are unchanged.
- ***The Life of Mohammad, the Prophet of Allah*** by Étienne (Nasreddine) Dinet
  and Sliman ben Ibrahim (The Paris Book Club, 1918): in the public domain.
  Ornamental pages and illustrations are not included.

## The Risale-i Nur (More → Library)
Bediüzzaman Said Nursî's *Risale-i Nur Külliyatı*, downloaded on demand from
this project's `library-data` release; nothing is bundled. Each edition's credit
line and source page show in the reader.

- **Turkish:** the Diyanet İşleri Başkanlığı *asıl nüsha* text (2016) as
  published by Hizmet Vakfı and Envar Neşriyat
  ([risalekulliyati.com](https://www.risalekulliyati.com)). Hizmet Vakfı told
  us in December 2026 that no written permission is needed for its use in the
  app.
- **Arabic** (İhsan Kasım es-Salihi's translation), **English**, **Spanish**
  and **Russian:** from İstanbul İlim ve Kültür Vakfı
  ([iikv.org](https://iikv.org)), credited and linked on every book. Converted
  for Salah Bar: chapters and print page numbers kept; iikv's credits and
  contents pages removed; some volumes split to match the Turkish books (الملاحق
  into the Barla, Kastamonu and Emirdağ Lâhikas; four parts of صيقل الإسلام into
  the Küçük Kitaplar). The words are unchanged.
- **Harakat on the Arabic:** in the Words, Letters and Flashes, from Hizmet
  Vakfı's hand-vowelled edition ([said-nursi.com](https://said-nursi.com));
  passages it lacks, and the other books, were vowelled by computer with
  [CATT](https://github.com/abjadai/catt) (Apache-2.0; only its output is
  published), and the reader says so. The edition's own text is unchanged.
- **Audiobooks:** Hizmet Vakfı's recordings, streamed from their own sites
  (risalekulliyati.com, rasaelalnour.com); nothing is copied. Our files only
  say which recording belongs to which chapter and when each paragraph begins,
  timed with faster-whisper (MIT).
- **Sentence pairing** between the editions was computed with LaBSE
  (Apache-2.0); **hadith sources** come from es-Salihi's footnotes and this
  project's hadith library.

## Share-card photographs (iPhone and iPad)
The 30 nature photographs behind the share cards' *Nature* style
(`app/SalahBar/Resources/CardBackgrounds/card-<name>.jpg`, cropped to 3:4 and
scaled to 1800×2400, with 180×240 swatches) come from Wikimedia Commons and are
each **public domain** (works of the U.S. National Park Service and other U.S.
agencies) or **CC0** (released by their photographers through Unsplash's
former CC0 licence): free to use and modify, no credit required. Their origins,
as kept in `CardBackgrounds/SOURCES.md`:

| File | Source on Wikimedia Commons | Author | Licence |
|---|---|---|---|
| `card-fog-sunrise.jpg` | [Fog Ocean Sunrise (22567407688).jpg](https://commons.wikimedia.org/wiki/File:Fog_Ocean_Sunrise_(22567407688).jpg) | Shenandoah National Park from Virginia | Public domain |
| `card-lake-mountains.jpg` | [Lake McDonald Sunrise 4 12 16 (26171445740).jpg](https://commons.wikimedia.org/wiki/File:Lake_McDonald_Sunrise_4_12_16_(26171445740).jpg) | GlacierNPS | Public domain |
| `card-dunes-sun.jpg` | [Sandscape (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Sandscape_(Unsplash).jpg) | Fabian Struwe _fabian_ | CC0 |
| `card-calm-sea.jpg` | [Calm-sea-haleiwa (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Calm-sea-haleiwa_(Unsplash).jpg) | Jeremy Bishop tidesinourveins | CC0 |
| `card-sea-sunset.jpg` | [Blue-Orange Gradient Sunset.jpg](https://commons.wikimedia.org/wiki/File:Blue-Orange_Gradient_Sunset.jpg) | The People's Internet | CC0 |
| `card-misty-pines.jpg` | [Dense fog in the woods (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Dense_fog_in_the_woods_(Unsplash).jpg) | Kash Goudarzi kash | CC0 |
| `card-milky-way.jpg` | [Magic Hour Milky Way (20555427831).jpg](https://commons.wikimedia.org/wiki/File:Magic_Hour_Milky_Way_(20555427831).jpg) | GlacierNPS | Public domain |
| `card-above-clouds.jpg` | [Summer above the clouds (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Summer_above_the_clouds_(Unsplash).jpg) | Liane Metzler liane | CC0 |
| `card-blue-clouds.jpg` | [Up in the Clouds (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Up_in_the_Clouds_(Unsplash).jpg) | Misuni K misuniphoto | CC0 |
| `card-green-meadow.jpg` | [Green Meadow (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Green_Meadow_(Unsplash).jpg) | Pär Pärsson godofadvertising | CC0 |
| `card-waterfall.jpg` | [Smooth waterfall (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Smooth_waterfall_(Unsplash).jpg) | Megan Johnston megancorkery | CC0 |
| `card-snowy-peak.jpg` | [Mount McKinley, Sunrise (6473159529).jpg](https://commons.wikimedia.org/wiki/File:Mount_McKinley,_Sunrise_(6473159529).jpg) | Denali National Park and Preserve | Public domain |
| `card-red-dunes.jpg` | [Otherworldly Dunes (53215961524).jpg](https://commons.wikimedia.org/wiki/File:Otherworldly_Dunes_(53215961524).jpg) | Great Sand Dunes National Park and Preserve | Public domain |
| `card-misty-forest.jpg` | [Fog rolls through the trees on the Petrified Forest Interpretive Trail (portrait) (48788931236).jpg](https://commons.wikimedia.org/wiki/File:Fog_rolls_through_the_trees_on_the_Petrified_Forest_Interpretive_Trail_(portrait)_(48788931236).jpg) | Yellowstone National Park | Public domain |
| `card-milky-way-tree.jpg` | [Milky Way From Inferno Cone (4fc3421b-c931-4347-a4f6-7b5806c41456).jpg](https://commons.wikimedia.org/wiki/File:Milky_Way_From_Inferno_Cone_(4fc3421b-c931-4347-a4f6-7b5806c41456).jpg) | Jacob W. Frank | Public domain |
| `card-rapeseed.jpg` | [Rapeseed-blue-sky (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Rapeseed-blue-sky_(Unsplash).jpg) | Sweet Ice Cream Photography sweeticecreamphotography | CC0 |
| `card-alpine-peaks.jpg` | [Snowy Mountains France (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Snowy_Mountains_France_(Unsplash).jpg) | Xavi Garcia thexav | CC0 |
| `card-palm-oasis.jpg` | [Lost Palms Oasis (52583481721).jpg](https://commons.wikimedia.org/wiki/File:Lost_Palms_Oasis_(52583481721).jpg) | Joshua Tree National Park | Public domain |
| `card-date-palm-sunset.jpg` | [Sunset palm tree in Goodyear (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Sunset_palm_tree_in_Goodyear_(Unsplash).jpg) | Brady Cook bradycookphotos | CC0 |
| `card-cloud-sea-dawn.jpg` | [Cloudy sunrise in the mountains (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Cloudy_sunrise_in_the_mountains_(Unsplash).jpg) | Karsten Würth (@inf1783) inf1783 | CC0 |
| `card-autumn-larches.jpg` | [Autumn woods across the lake (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Autumn_woods_across_the_lake_(Unsplash).jpg) | Sam Ferrara samferrara | CC0 |
| `card-aurora-birches.jpg` | [Aurora borealis over Lapland (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Aurora_borealis_over_Lapland_(Unsplash).jpg) | Vincent Guth vingtcent | CC0 |
| `card-dune-stars.jpg` | [Big Dipper Constellation Over Dunes (38836718054).jpg](https://commons.wikimedia.org/wiki/File:Big_Dipper_Constellation_Over_Dunes_(38836718054).jpg) | Great Sand Dunes National Park and Preserve | Public domain |
| `card-blue-hour-lake.jpg` | [Still waters by the mountains (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Still_waters_by_the_mountains_(Unsplash).jpg) | Paul Summers somonesummers | CC0 |
| `card-leaf-drop.jpg` | [Green Leaf With Water Drop, Frankfurt, Germany (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Green_Leaf_With_Water_Drop,_Frankfurt,_Germany_(Unsplash).jpg) | Jan northlandscapes | CC0 |
| `card-snow-ghosts.jpg` | [Frozen winter forest (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Frozen_winter_forest_(Unsplash).jpg) | Les Anderson lesanderson | CC0 |
| `card-river-valley.jpg` | [Wet mountain valley (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Wet_mountain_valley_(Unsplash).jpg) | Kalen Emsley kalenemsley | CC0 |
| `card-canyon-sunset.jpg` | [Grand Canyon at Sunset (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Grand_Canyon_at_Sunset_(Unsplash).jpg) | Jad Limcaco jadlimcaco | CC0 |
| `card-dark-waves.jpg` | [Monochrome icelandic waves (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Monochrome_icelandic_waves_(Unsplash).jpg) | Tobias van Schneider vanschneider | CC0 |
| `card-lavender.jpg` | [Lavender field (Unsplash).jpg](https://commons.wikimedia.org/wiki/File:Lavender_field_(Unsplash).jpg) | Annie Spratt anniespratt | CC0 |

## Quran recitations
The Quran player streams (and, on request, downloads) recitations from
**mp3quran.net**, https://mp3quran.net, using its public API. The reciters
list bundled with the app comes from the same API. mp3quran.net's policy
(https://www.mp3quran.net/eng/privacy, "Copyrights") states: "All rights are
available to everyone, and we allow any visitor or developer to copy any
material or use any link on the websites". The recordings belong to their
reciters and producers and are not covered by Salah Bar's license.

Quran radio plays mp3quran.net's live stations, listed by the same API
(`/api/v3/radios`) and streamed from qurango.net, which the same policy page
names as one of mp3quran.net's own sites. The programmes belong to their
reciters, speakers and producers and are not covered by Salah Bar's license.

## Duas (Hisn al-Muslim)
The Duas window has the Arabic text and chapters of **Hisn al-Muslim** (Fortress
of the Muslim) by Sa'id ibn Wahf al-Qahtani, as published by
**hisnmuslim.com** (https://www.hisnmuslim.com) through its public API, and
streams (and, on request, downloads) that site's recording of each dua. The
chapter titles and meanings in every language were translated from the Arabic
for Salah Bar. The recordings belong to their producers and are not covered by
Salah Bar's license.

### The other dua reciters
Besides hisnmuslim.com's reciter (Hamad al-Duraihim, the default), *Reading and
voice* can play each dua in the recordings of four other reciters, streamed (and,
on request, downloaded) from where they are published. Each dua was found in the
reciter's own files with speech recognition (`scripts/dua-reciters/`), and where a
reciter has no recording of a dua, al-Duraihim's plays. The recordings are played
unchanged and belong to their reciters and publishers; none of the sources states a
licence, and they are not covered by Salah Bar's license:

- **Sulayman al-Shuwaihi** and **Walid Abu Ziyad**: from
  [IslamHouse.com](https://islamhouse.com) (d1.islamhouse.com).
- **Abu Ahmad al-Shaydhmi**: his own upload on
  [archive.org](https://archive.org/details/shaydzmi19).
- **The Dua & Zikr app's reciter**: the Greentech Apps Foundation's Hisn al-Muslim
  audio on [archive.org](https://archive.org/details/HisnulMuslimAudio_201510).

## The 99 Names of Allah
The names and their order are at-Tirmidhi's list (Jami' at-Tirmidhi 3507), in the
public domain, as are their standard transliterations; their meanings in all twelve
languages and the explanations (English, Turkish, Arabic) were written for Salah Bar
(`app/Packages/SalahCore/Names/names.json`, made into `NamesGenerated.swift` by
`scripts/gen-names.py`). The Quran words shown with each name are the Tanzil Quran
Text above, verbatim.

The recording of each name is by **Mohammed Sadiq** (GraphicJunction.com), published
on [Wikimedia Commons](https://commons.wikimedia.org/wiki/Category:Arabic_pronunciation_of_names_of_God_in_Islam)
(`01-ar-rahman.ogg` … `99-as-sabur.ogg`) under the
[Creative Commons Attribution-ShareAlike 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
licence. The app streams (and, on request, downloads) Commons' MP3 transcode of each
file from upload.wikimedia.org, never bundles them and doesn't change them; the
names screen credits the recordings. They are not covered by Salah Bar's license.

## EveryAyah (Hifz mode)
For recitations that mp3quran.net has no ayah timings for, Hifz
(memorisation) mode downloads the ayahs it repeats, one MP3 per ayah, from
**EveryAyah.com** (formerly VerseByVerseQuran.com), https://everyayah.com,
and keeps them on the Mac (Application Support/Salah Bar/Quran/everyayah).
Which EveryAyah folder belongs to which recitation is listed in
`app/Packages/SalahCore/Sources/SalahCore/Quran/EveryAyah.swift`.
EveryAyah publishes no terms of use on its site today. Its timing files
(https://everyayah.com/data/timings_files/000_disclaimer.txt) ask products
that use them to link back to the site, and its former licence page
(versebyversequran.com/site/license, 2012) pointed to Creative Commons
Attribution-NonCommercial 2.5 Canada. Salah Bar credits it with a link in
the Hifz view ("Audio: EveryAyah.com"), plays the recordings unchanged
(only the files' ID3 tags, and any stray bytes before the audio, are
removed) and is free. The recordings belong to their reciters and producers
and are not covered by Salah Bar's license.

## Adhan recordings
These bundled recordings are used under open licences (Salah Bar trims them,
evens out their volume and converts them; the CC BY-SA ones stay under CC BY-SA):

- "Call to prayer from the Prophet's Mosque" by ejaz215, CC BY 3.0
  (https://creativecommons.org/licenses/by/3.0/), via Wikimedia Commons:
  https://commons.wikimedia.org/wiki/File:33937_ejaz215_call-to-prayer-from-the-prophet-s-mo.ogg
- "AZAAN in Makkah" by Seyfula Islam, CC BY 3.0, via Wikimedia Commons:
  https://commons.wikimedia.org/wiki/File:Adhan,_Great_Mosque_of_Mecca_-_Jan_21,_2013.webm
- "Eid al-Fitr Fajr azan at Malmö Mosque" (muezzin Besim Azemi) by Islamic
  Center Malmö, CC BY 3.0, via Wikimedia Commons:
  https://commons.wikimedia.org/wiki/File:Eid_al-Fitr_Fajr_azan_at_Malmö_Mosque_-_19_August_2012.webm
- "Adhan in Shalqar mosque" by Esetok, CC BY-SA 4.0
  (https://creativecommons.org/licenses/by-sa/4.0/), via Wikimedia Commons:
  https://commons.wikimedia.org/wiki/File:Adhan_in_Shalqar_mosque.webm
- "Islamic Call to Prayer (Dhuhr Adhan Audiophile Field Recording from
  Hamtramck, MI)" by RJStefanski, CC BY 3.0, via Freesound:
  https://freesound.org/people/RJStefanski/sounds/255231/
- "adzan-forest" by bagustris (Bagus Tris Atmaja), CC0, via Freesound:
  https://freesound.org/people/bagustris/sounds/508441/

The other adhan recordings, bundled and in the online library, belong to
their reciters and producers and are not covered by Salah Bar's license.

## Official prayer-time data
Salah Bar's accuracy-test data comes from
Diyanet İşleri Başkanlığı (namazvakitleri.diyanet.gov.tr) and Aladhan
(aladhan.com), and is used only to test accuracy.
