# ProspectAI

A map of 2.17 million oil and gas well records from six states, and a ranking of the undrilled land between them.

**See it:** https://ridgify.github.io/ProspectAI/

## What it does
For any point in six producing areas, the model counts the wells within about 1, 5, 10 and 25 kilometers and checks what share of them produced. It scored 80,598 spots at 0.75 or higher. After removing spots close to known wells, repeats within 2 kilometers, and places where the data is missing, 12,616 are left.

## How it tested
Trained on older Texas Permian wells and tested on later ones, four times. Average AUC was 0.74, where 0.5 is a coin flip. The page shows each test next to the share of all test wells that produced.

## Limits
- It only knows where wells are and how they turned out. It has no view of the rock.
- New Mexico and North Dakota report few dry holes, so scores there are probably too generous.
- At least five counties are missing from the data.
- The data is from spring 2026.

## How the page works
One HTML file with no libraries, trackers or API keys. Every well record is packed into a 1.7 MB file and drawn in the browser.

Built by Nick Ridgway with AI coding tools. Map outlines come from [us-atlas](https://github.com/topojson/us-atlas) and the typeface is [Archivo](https://github.com/Omnibus-Type/Archivo).
