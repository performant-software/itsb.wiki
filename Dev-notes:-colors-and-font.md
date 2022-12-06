# Colors and font

Here are some notes about changing author colors and the font used across the app.

## Colors

### In Python

* Colors are currently set [in the Python script](https://github.com/performant-software/itsb/blob/58050c0a81e5a5eb5095b5eda559e0aea491417a/script/convertJSON.py#L47-L57), using two [Seaborn palettes](https://seaborn.pydata.org/tutorial/color_palettes.html) ("bright" and "dark") in sequence.
* The [block afterwards](https://github.com/performant-software/itsb/blob/58050c0a81e5a5eb5095b5eda559e0aea491417a/script/convertJSON.py#L62-L70) can be uncommented to set the colors manually, though note that there must be at least 12 colors (since that's the number of authors).
* These colors must be in the format `[r, g, b, a]` where each is a value from 0 to 255.
* The colors here will be added to the JSON-LD Person records ([`authors.json`](https://github.com/performant-software/itsb/blob/main/public/data/authors.json)) outputted from the Python script.

### In JavaScript

* Colors are currently accessed by pulling the `color` value from each JSON-LD Person record.
* They are used for [arcs in the Itineraries layer](https://github.com/performant-software/itsb/blob/58050c0a81e5a5eb5095b5eda559e0aea491417a/src/components/ItinerariesLayer/ItinerariesLayer.js#L102) and [names in the authors list](https://github.com/performant-software/itsb/blob/e94a43867a2325b9d14f226328ab38cffe446192/src/components/AuthorSelect/AuthorSelect.jsx#L69).
* Both of those could be overridden, though it is recommended to then edit the Python script to remove the `color` field from the JSON-LD data, so that there is no mismatch between the data and the frontend.

## Font

* The font DM Sans is used across the site currently. It is [inherited from Peripleo](https://github.com/peripleo/peripleo/blob/main/src/index.css).
* To change, set the font in the following places:
  - [`html, body, #app` CSS block](https://github.com/performant-software/itsb/blob/cf0b26a4f0374f5570328e19a57113fba194cb4d/src/index.css#L27-L32)
  - [Month range input](https://github.com/performant-software/itsb/blob/cf0b26a4f0374f5570328e19a57113fba194cb4d/src/components/MonthRangeInput/MonthRangeInput.css#L58)