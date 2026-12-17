# Geoapify CLI Reverse Geocoder

A Node.js CLI tool for **batch reverse geocoding**: it reads latitude/longitude pairs from a CSV file and turns each one into an address with the [Geoapify Reverse Geocoding API](https://www.geoapify.com/reverse-geocoding-api/).

> 🧰 Use as a command-line utility or import as a Node.js module.

## 📚 Table of Contents

* [🚀 Features](#features)
* [📦 Installation & Dependencies](#installation--dependencies)
* [📁 Usage](#usage)
* [📄 CSV Format](#csv-format)
* [📝 Output Formats](#output-formats)
* [⚠️ Error Handling & Retries](#error-handling--retries)
* [📊 Sample Logs](#sample-logs)
* [🔐 API Access Requirements](#api-access-requirements)

## Features

* Reads `lat` and `lon` columns from a CSV file (column names can be changed in the script)
* Built-in rate limiting using `@geoapify/request-rate-limiter` (default: 5 requests/second)
* Retries failed lookups, up to 3 times by default
* Writes JSON or NDJSON files, or prints the results to the console
* Keeps the original row order in the output
* Skips invalid or empty coordinates with a warning, without sending a request
* Reads the API key from the `GEOAPIFY_API_KEY` environment variable or the `--api-key` option
* Can be used via CLI or as a Node.js module

## Installation & Dependencies

### Requirements

* **Node.js v18+**: required for native `fetch()` support
* **Geoapify API key**: get one for free at [myprojects.geoapify.com](https://myprojects.geoapify.com/), no credit card required

### Dependencies

This project uses the following NPM packages (already listed in `package.json`):

* [`@geoapify/request-rate-limiter`](https://www.npmjs.com/package/@geoapify/request-rate-limiter): request throttling
* [`commander`](https://www.npmjs.com/package/commander): CLI argument parsing
* [`csv-parser`](https://www.npmjs.com/package/csv-parser): CSV file parsing

### Install

In the project folder, run:

```bash
npm install
```

## Usage

You can use the reverse geocoder as a **command-line tool** or as a **Node.js module** in your own scripts.

### Set your API key

Keep the key out of your code and pass it through an environment variable:

```bash
export GEOAPIFY_API_KEY=YOUR_API_KEY
```

On Windows (PowerShell): `$env:GEOAPIFY_API_KEY="YOUR_API_KEY"`.

You can also pass the key with `-k YOUR_API_KEY`. The option takes precedence over the environment variable.

### Run the sample

`npm start` reverse geocodes the 10 US city centers in `sample-coordinates.csv` and writes `results.json`:

```bash
npm start
```

### Command Line Usage

#### Basic Example

```bash
node reverse-geocoder.js -i coordinates.csv
```

Without `--output`, the results are printed to the console as a JSON array.

#### Full Example with All Options

```bash
node reverse-geocoder.js \
  --api-key YOUR_API_KEY \
  --input coordinates.csv \
  --output results.ndjson \
  --output-format ndjson \
  --rate-limit 5 \
  --max-retries 3
```

### CLI Options

| Option            | Short | Description                                                  | Default                    |
| ----------------- | ----- | ------------------------------------------------------------ | -------------------------- |
| `--api-key`       | `-k`  | Your Geoapify API key                                        | `GEOAPIFY_API_KEY` env var |
| `--input`         | `-i`  | **(Required)** Path to the CSV file with coordinates         | –                          |
| `--output`        | `-o`  | Path to write the results to; without it, results go to the console | –                   |
| `--output-format` | `-f`  | Output format: `json`, `ndjson`, or `console`                | `ndjson`                   |
| `--rate-limit`    | `-r`  | Requests per second, from 0.1 to 1000                        | `5`                        |
| `--max-retries`   |       | Retry passes for failed lookups                              | `3`                        |
| `--no-retry`      |       | Don't retry failed lookups                                   | retries on                 |

The script stops with an error if no API key is set by either way.

### Programmatic Usage

You can also import the geocoder into your own Node.js script. Options you leave out get the CLI defaults, and `apiKey` defaults to the `GEOAPIFY_API_KEY` environment variable:

```js
const { reverseGeocodeCoordinates } = require('./reverse-geocoder');

async function main() {
  const results = await reverseGeocodeCoordinates({
    inputFile: 'coordinates.csv',
    outputFile: 'results.json',   // leave out to print the results to the console
    apiKey: process.env.GEOAPIFY_API_KEY,
    rateLimit: 5,
    outputFormat: 'json',
    retryFailedRequests: true,
    maxRetries: 3
  });

  console.log(`Processed ${results.length} rows`);
}

main();
```

The function returns the same array that is written to the output, one entry per CSV row.

## CSV Format

The input CSV file must have a header row and one point per row.

### Default Column Names

By default, the script reads the `lat` and `lon` columns. Other columns are kept in `originalRow` in the output.

```csv
lat,lon
40.7128,-74.0060
34.0522,-118.2437
41.8781,-87.6298
```

### Custom Column Mapping

If your file uses different column names, for example `latitude` and `longitude`, change `columnMapping` in `DEFAULT_CONFIG` at the top of `reverse-geocoder.js`:

```js
columnMapping: {
  lat: 'latitude',
  lon: 'longitude'
}
```

There is no CLI option for this.

### Valid Coordinates

Only numeric values within the coordinate range are sent to the API:

* Latitude: -90 to 90
* Longitude: -180 to 180

Rows with missing or invalid values are skipped with a warning and appear in the output as failed entries (see [Error Handling & Retries](#error-handling--retries)).

## Output Formats

Choose the output format with the `--output-format` (`-f`) option: `json`, `ndjson`, or `console`. Every entry contains:

| Field                 | Description                                                          |
| --------------------- | -------------------------------------------------------------------- |
| `success`             | `true` if the API returned an address                                |
| `originalCoordinates` | The coordinates sent to the API as a `"lat,lon"` string, or `"invalid"` for skipped rows |
| `result`              | The first result of the Reverse Geocoding API, with all its fields (successful lookups only) |
| `error`               | The reason a row failed (failed entries only)                        |
| `originalRow`         | The CSV row as it was read                                           |
| `originalIndex`       | The zero-based row index (rows sent to the API only)                 |

### JSON Format

A single JSON array with all entries. Recommended for smaller datasets. Here is one entry, with the `result` object shortened:

```json
[
  {
    "success": true,
    "originalCoordinates": "34.0522,-118.2437",
    "result": {
      "name": "Los Angeles Police Department Headquarters",
      "formatted": "Los Angeles Police Department Headquarters, 100 West 1st Street, Los Angeles, CA 90012, United States of America",
      "street": "West 1st Street",
      "housenumber": "100",
      "city": "Los Angeles",
      "state": "California",
      "postcode": "90012",
      "country": "United States",
      "country_code": "us",
      "lat": 34.0519237,
      "lon": -118.2447413,
      "result_type": "amenity"
    },
    "originalRow": { "lat": "34.0522", "lon": "-118.2437" },
    "originalIndex": 1
  }
]
```

The full `result` object also contains fields such as `county`, `timezone`, `plus_code`, `place_id`, `bbox`, and `datasource`. See the [Reverse Geocoding API documentation](https://apidocs.geoapify.com/docs/geocoding/reverse-geocoding/) for the complete list.

### NDJSON Format (default)

One JSON object per line. Useful for streaming or processing large datasets:

```
{"success":true,"originalCoordinates":"34.0522,-118.2437","result":{...},"originalRow":{"lat":"34.0522","lon":"-118.2437"},"originalIndex":1}
{"success":false,"originalRow":{"lat":"abc","lon":"10"},"originalCoordinates":"invalid","error":"Invalid or missing coordinates"}
```

### Console Output

With `--output-format console`, or without `--output`, the results are printed to stdout as a formatted JSON array after the log lines. Logs also go to stdout, so write to a file if you need clean JSON.

## Error Handling & Retries

### What’s Handled

* **Empty or invalid coordinates**
  Rows with missing, non-numeric, or out-of-range `lat`/`lon` values are not sent to the API. They are logged with a warning and added to the output as `"success": false` with `"error": "Invalid or missing coordinates"`. They are not retried.

* **Failed lookups**
  A lookup fails on a network error, a non-200 HTTP response (for example `HTTP 401: Unauthorized` for a wrong API key or `HTTP 429` when the rate limit is exceeded), or an empty result (`No results found`). After the first pass, all failed lookups are retried together, up to `--max-retries` passes, at the same rate limit and without an extra delay. Use `--no-retry` to turn retries off.

* **Rate limiting**
  `@geoapify/request-rate-limiter` sends at most `--rate-limit` requests per second, so you stay within your plan's limit. An HTTP 429 response is treated like any other failed lookup.

* **File errors**
  If the input file doesn't exist, the script stops with an error before sending any requests. Errors while reading or writing a file are logged as `Fatal error` and stop the script.

### Output Consistency

* Output files always follow the order of the input rows, whatever order the responses arrive in.
* Every row, successful or not, keeps its `originalRow`.
* Each retry pass is logged, and the summary counts skipped rows as failed.

## Sample Logs

The script logs each step with a timestamp. Here is a run on a three-row file with one invalid row:

```
[2026-11-19T12:36:45.777Z] INFO: Read 3 rows from test.csv
[2026-11-19T12:36:45.780Z] WARNING: Skipping invalid coordinates at row 2
[2026-11-19T12:36:45.780Z] INFO: Starting reverse geocoding of 2 valid coordinates at 5 requests per second
[2026-11-19T12:36:46.492Z] INFO: ✓ Reverse geocoded: 34.0522,-118.2437
[2026-11-19T12:36:46.705Z] INFO: ✓ Reverse geocoded: 41.8781,-87.6298
[2026-11-19T12:36:46.705Z] INFO: Processing complete: 2 successful, 1 failed
[2026-11-19T12:36:46.706Z] INFO: Results written to results.json
```

And a run with a wrong API key, `--max-retries 2`:

```
[2026-11-19T12:36:46.752Z] INFO: Read 1 rows from one.csv
[2026-11-19T12:36:46.754Z] INFO: Starting reverse geocoding of 1 valid coordinates at 5 requests per second
[2026-11-19T12:36:46.894Z] WARNING: ✗ Failed: 34.0522,-118.2437 - HTTP 401: Unauthorized
[2026-11-19T12:36:46.894Z] INFO: Retry attempt 1/2: 1 failed requests...
[2026-11-19T12:36:47.042Z] WARNING: ✗ Retry failed: 34.0522,-118.2437 - HTTP 401: Unauthorized
[2026-11-19T12:36:47.042Z] INFO: Retry attempt 2/2: 1 failed requests...
[2026-11-19T12:36:47.141Z] WARNING: ✗ Retry failed: 34.0522,-118.2437 - HTTP 401: Unauthorized
[2026-11-19T12:36:47.141Z] WARNING: 1 requests still failed after 2 retry attempts
[2026-11-19T12:36:47.141Z] INFO: Processing complete: 0 successful, 1 failed
[2026-11-19T12:36:47.142Z] INFO: Results written to r2.json
```

### Log Levels

* `INFO`: file read, successful lookups, retry passes, summary
* `WARNING`: skipped rows and failed lookups
* `ERROR`: problems that stop the script, such as a missing input file, an invalid API key or rate limit value, or a file read/write error

## API Access Requirements

This tool uses the [Geoapify Reverse Geocoding API](https://apidocs.geoapify.com/docs/geocoding/reverse-geocoding/).

### Requirements

* **Geoapify API key**: required for every request.
  Get your free API key at [myprojects.geoapify.com](https://myprojects.geoapify.com/).

* **Limits on the Free plan** (see [Geoapify pricing](https://www.geoapify.com/pricing/)):

  * Up to **5 requests per second**, which matches the default `--rate-limit`
  * **3,000 credits per day**; one reverse geocoding request costs 1 credit, so up to 3,000 rows per day. Retries count as requests too.

* **Node.js version**: Node.js 18+ for native `fetch()` support

### Best Practices

* Don't hardcode your API key in scripts, `package.json`, or committed config files. Use the `GEOAPIFY_API_KEY` environment variable.
* For large datasets:
  * Increase `--rate-limit` to match a paid plan
  * Split the workload into several files and runs
  * Schedule jobs so you stay within the daily credits
  * Consider the [Batch Geocoding API](https://apidocs.geoapify.com/docs/geocoding/batch/), which processes large lists asynchronously; batch requests are counted at half the credits of single calls
