# Open-source parts and their licences

Everything else in this folder was written new for this entry.

## In the app that people open

| Part | Version | Licence |
|---|---|---|
| react | 19.3.1 | MIT |
| react-dom | 19.3.1 | MIT |
| scheduler | 0.28.0 | MIT |
| tesseract.js | 7.0.0 | Apache-2.0 |
| tesseract.js-core | 7.0.0 | Apache-2.0 |
| @tesseract.js-data/eng | 1.0.0 | MIT |
| @tesseract.js-data/ara | 1.0.0 | MIT |
| zod | 4.6.7 | MIT |
| Atkinson Hyperlegible Next (font, Braille Institute) | 6.0.0 | OFL-1.1 |
| Readex Pro (font, for Arabic) | 6.0.0 | OFL-1.1 |
| bmp-js | 0.1.0 | MIT |
| idb-keyval | 6.3.0 | Apache-2.0 |
| is-url | 1.2.4 | MIT |
| regenerator-runtime | 0.13.11 | MIT |
| wasm-feature-detect | 1.10.1 | Apache-2.0 |
| zlibjs | 0.3.1 | MIT |

What they do: React draws the screen. Tesseract turns the photo into text on the device. The two data files are its English and Arabic reading models. The npm packages say MIT; the original data comes from the Tesseract project, which is Apache-2.0. Zod checks the shape of data.

## The word list

`data/english.txt.gz` has about 69,000 English words. The app uses it to notice a word that nobody prints, and to call that line "not clear". It never changes a letter. `scripts/words.ts` made it from two lists, and keeps the words that stand in both:

| List | Terms |
|---|---|
| The words inside Tesseract's English reading model | Apache-2.0, as above |
| "web2", Webster's Second International of 1934, as it comes with macOS and BSD | The note that comes with it says that the copyright of 1934 has lapsed |

Words that are newer than 1934 were added by hand.

## In the optional helper server, only used with a key

| Part | Version | Licence |
|---|---|---|
| @anthropic-ai/sdk | 1.25.0 | Apache-2.0 |

## Tools used to build and test, not in the app

| Part | Version | Licence |
|---|---|---|
| typescript | 7.1.2 | Apache-2.0 |
| esbuild | 0.28.2 | MIT |
| tsx | 4.23.16 | MIT |
| playwright-core | 1.66.1 | Apache-2.0 |
| axe-core | 4.14.1 | MPL-2.0 |
| jpeg-js | 0.4.4 | BSD-3-Clause |

## Outside services, off unless there is a key

Google Gemini, Anthropic Claude and Deepgram. Their own terms apply.
