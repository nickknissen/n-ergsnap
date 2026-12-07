# Choosing between OCR readings

The app does not show several OCR readings of a scan side by side for the user to pick from. Each scan produces one reading, which the user corrects in the editable review table.

## Why this is out of scope

The default engine, PP-OCRv6, does a single read of the photo. There are no alternative readings to offer, so a picker would only ever appear on the Tesseract fallback, used on browsers without WebAssembly SIMD.

Even there, the Tesseract path stops at the first attempt that parses into rows, so a second reading rarely exists. Producing one for every scan would mean always running the extra attempts, adding one or two slow Tesseract reads on the devices that are already slowest.

Running several readers and letting a trust score or the user choose was considered when the engine was picked, and rejected: a second reader adds about 4 MB to download for little accuracy gain (see the OCR accuracy research notes).

Wrong cells are better handled by improving the single reading and by editing in the review table, which is always available.

## Prior requests

- #2: "Let the user pick between candidate readings"
