This page describes every option Anvilord has.

## Required

### `--world (-w)`

Input world folder. It must contain region, entities or poi folders in order to let Anvilord to do something.

### `--output (-o)`

Output ZIP file.

### `--verbose (-v)`

Enables debug messages. Enables file paths printing while packaging (non-)region files, real-time display of current chunk and time elapsed doing region squashing.

### `--version`

Prints program's version and exits.

## General

### `--disable-quick-compression`

Disables skipping chunks, that have allocated one section (4 KiB) in region file. By default, Anvilord skips these fragments to squash worlds quicker.

Useful, if world is going to be packaged into an archive.

### `--disable-region-integrity`

Before region squashing begins, Anvilord checks region files for any errors. This is done to prevent time loss due to corrupted chunks/possible errors in the actual compression process.

If you're brave enough, you can disable this check.

### `--disable-datetime-preservation`

Disables modified date and time preservation.

### `--disable-gzip-data-recompression`

Disables recompression of GZip data, such as level data, maps, scoreboards.

### `--disable-json-data-minification`

Disables JSON data minification, such as player's advancements.

## Compression

### `--compression-scheme (-s)`

Chooses compression scheme. Here's the list of supported ones:

- gzip;
- zlib (default);
- Uncompressed.

Although Minecraft uses exclusively zlib, it is capable of decompressing [gzip](https://en.wikipedia.org/wiki/Gzip), [zlib](https://en.wikipedia.org/wiki/Zlib) and uncompressed (since 1.15.1) fragments. Dedicated servers may use [LZ4](https://en.wikipedia.org/wiki/LZ4_(compression_algorithm)) and custom compression algorithms (since 1.20.5 or 24w04a, 24w05a respectively). Last two are not supported.

It is recommended to use zlib for better compatibility. For world archival or/and web upload it is recommended to use uncompressed, since ZIP archives are usually compressed by [Deflate](https://en.wikipedia.org/wiki/Deflate).

### `--compression-level (-c)`

Chooses compression level for Python's compression tools. By default it uses 9, since Anvilord was created to cut world's size.

Note, that you can't set zero compression level, because it will result in uncompressed data.

### `--zopfli-chunk`

Use [Zopfli](https://en.wikipedia.org/wiki/Zopfli) to compress chunks. This library achieves higher compression ratios at the cost of being brutally slower.

Enable this option if you want to fight for every saved byte.

### `--zopfli-gzip`

Use Zopfli to compress GZip data. This affects only GZip-compressed files, not region squashing.

### `--zopfli-output`

Use Zopfli to compress ZIP output. Recommended for byte-saving warriors.

### `--zopfli-iterations`

Set Zopfli iteration count. More iterations means higher compression at the cost of processing time. Default: 15.

### `--zopfli-disable-block-splitting`

Disables stream block splitting for Zopfli.

### `--zopfli-block-splitting-max`

Sets maximum blocks allowed for stream to be split to for Zopfli.