# News Slider — `block_newsslider`

🇫🇷 Version française : [README.fr.md](README.fr.md)

The "News Slider" plugin for Moodle adds a customizable scrolling news banner to pages, which can
for example display your course or site announcements. It is shared by the Septeo Academy,
YPareo LMS and YPareo NEO LMS platforms.

## Features

1. **Simplicity & compatibility**: a block easy to set up and compatible with different Moodle
   themes.
2. **Customizable color**: the accent color is configurable to adapt to your graphic charter
   (affects the label, category labels and navigation dots).
3. **Up to 6 simultaneous announcements**: each news item can contain a title/category, a text
   description, and an optional link (opens in the same tab or a new tab).
4. **Images with carousel**: each news item supports up to 5 images. When multiple images are
   uploaded, navigation arrows and dot indicators appear inside the item, allowing users to
   browse through them.
5. **Video support**: each news item can optionally include a video. Supported sources:
   - YouTube (the URL is automatically converted to a privacy-friendly `youtube-nocookie.com`
     embed);
   - Vimeo (the URL is automatically converted to an embed);
   - direct video file (mp4, webm, ogg), rendered with a native `<video>` element.
6. **Uniform height**: if at least one news item has a media element (image or video), all
   items — including text-only ones — adopt the same fixed height, preventing the block from
   resizing during transitions.
7. **List display mode**: instead of the carousel, the news can be displayed as a dated list.
   Each entry shows its category, date, headline and excerpt, one below the other. Images and
   videos are not displayed in this mode, but they are kept and shown again when the carousel
   comes back.
8. **All news page**: an optional "All news" link at the bottom of the block, in both display
   modes, opens a page (`/blocks/newsslider/news.php`) listing every news item with its media
   and its full content.
9. **User-profile targeting**: each news item can be restricted to users who match specific
   values in a custom user profile field. When enabled, the item is only shown if the logged-in
   user's profile field value is among the allowed values. Site administrators always see all
   items regardless of the filter. The same rule applies on the All news page.
10. **"FilterCodes friendly"**: news content goes through Moodle's text filters, so the
    FilterCodes filter can inject user-specific information into it.

The block can be added to the site home page, the Dashboard and course pages.

## Configuration

The settings are global: they apply to every instance of the block. Site administrators find
them under _Site administration > Plugins > Blocks > News Slider_. Managers who are not site
administrators edit the same settings on `/blocks/newsslider/managesettings.php`.

### Global settings

| Setting | Description |
|---|---|
| Customizable color | Accent color used for the label block, category text, and navigation dots. |
| Block title | Text displayed in the left (or top) label. |
| Cycle time | Delay in milliseconds before the slider moves to the next item (default 6000). |
| List display mode | Displays the news as a dated list instead of the carousel. Off by default. |
| All news page | Adds the "All news" link and page. Off by default. |

### Per-news settings (News 1–6)

News items 2–6 are collapsed by default and can be expanded by clicking the heading. The title
and content of news 1 are mandatory.

| Setting | Description |
|---|---|
| News title | Category label displayed above the content. |
| Tag colour | Optional named colour of this news item's tag (blue, cyan, green, yellow, pink, red, orange, teal, purple, indigo, neutral). Left on "Block colour", the tag keeps the customizable color. |
| News date | Date displayed in list display mode. |
| News headline | Headline displayed in bold in list display mode, above the content used as an excerpt. If left empty, the content is used as the headline and no excerpt is displayed. |
| News content | Main text of the news item. |
| News link | URL the item links to (leave as `#` for no link). |
| Open in new tab | Whether the link opens in a new browser tab. |
| News images | File manager – upload up to 5 images (JPG, PNG, GIF, WebP); a carousel is shown if there is more than one image. |
| News video URL | YouTube, Vimeo, or direct video file URL. |
| User targeting filter | See below. |

### User-profile targeting filter

1. **Enable**: check "Enable filtering by user profile field".
2. **Field**: select one of the available custom profile fields (types `menu`, `checkbox` and
   `text` are shown).
3. **Allowed values**: check every value that should be allowed. Only users whose profile field
   contains one of the checked values will see this news item.

The filter is evaluated server-side. Site administrators bypass it and always see all items.

### Capabilities

| Capability | Granted by default to | Effect |
|---|---|---|
| `block/newsslider:addinstance` | Teacher, Manager | Adds the block to a page. |
| `block/newsslider:myaddinstance` | Authenticated user | Adds the block to their Dashboard. |
| `block/newsslider:managesettings` | Manager | Edits the block settings without being a site administrator. |

## Requirements

- Moodle 4.5 to 5.2 (`requires = 2024100700`, `supported = [405, 502]`).
- Optional: the FilterCodes text filter, to personalise the news content.

## Installing

### Installing via uploaded ZIP file

1. Log in to your Moodle site as an admin and go to _Site administration > Plugins > Install
   plugins_.
2. Upload the ZIP file with the plugin code.
3. Check the plugin validation report and finish the installation.

### Installing manually

Put the contents of this directory in

    {your/moodle/dirroot}/blocks/newsslider

or, on Moodle 5.1 and later:

    {your/moodle/dirroot}/public/blocks/newsslider

Then log in as an admin and go to _Site administration > Notifications_, or run

    $ php admin/cli/upgrade.php

## Personal data

The block stores no personal data (`classes/privacy/provider.php` is a `null_provider`). The
targeting filter reads the current user's profile field at display time and saves nothing.

## Known limitations

- The settings are site-wide: every instance of the block shows the same news.
- The managers' settings page, `/blocks/newsslider/managesettings.php`, is not linked from the
  administration menu: it is opened by its address.

## Development

- **AMD build files**: the files in `amd/build/` must be regenerated after any change to
  `amd/src/`, from the Moodle root, one file at a time:
  `npx grunt amd --files=blocks/newsslider/amd/src/<module>.js` (on Moodle 5.1 and later,
  `public/blocks/…`). The build files shipped in this repository are equivalent to the source
  files and work in both development and production mode.
- **CSS**: `styles.css` has no SCSS source in this repository and is edited directly. The
  `.gitignore` excludes `styles.scss`: introducing one requires removing that line first, or only
  the compiled file would ship.
- **Image file areas**: images are stored in the `block_newsslider` component, file areas named
  `newsimage01` … `newsimage06`, served by the `block_newsslider_pluginfile()` function in
  `lib.php`.
- **Targeting data format**: the targeting filter stores its configuration as a JSON string:
  `{"enabled":true,"field":"department","values":["IT","HR"]}`.
- **One settings definition**: `block_newsslider_populate_settings()` in `lib.php` builds the
  settings page for both `settings.php` (site administrators) and `managesettings.php`
  (managers).
- **One loader**: the block and the All news page both read the news through
  `\block_newsslider\local\news_loader`, so the targeting filter applies to both.

## License

2023 YMAG info@ymag.fr https://www.ymag.fr/

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <https://www.gnu.org/licenses/>.
