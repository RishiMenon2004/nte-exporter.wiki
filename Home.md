NTE History Exporter reads the game's network traffic and turns it into JSON that
tracker sites can import. These docs cover building on those exports and working on
the exporter itself. If you just want to use it, start with the
[project README](https://github.com/RishiMenon2004/nte-exporter/blob/main/README.md).

## Where to start

**I run a tracker site**

1. [Export format](Export-Format): the JSON files, and how to import them without
   duplicates.
2. [Direct import](Direct-Import): let users send a capture to your site with one
   click.

**I want to work on the exporter**

1. [Development](Development): set up, run, test, and find the code for a change.
2. [Architecture](Architecture): how a packet becomes an export.
3. Then the guide for the part you're changing:
   - [Desktop GUI](Desktop-GUI)
   - [Mapping updates](Mapping-Updates): reward, achievement and item names
   - [Building and releasing](Packaging)

**A capture is missing something, or a game update broke decoding**

1. [Debugging captures](Capture-Diagnostics): see why a page was rejected, and
   replay a capture without the game.
2. [Packet format](Packet-Format): what the game sends, byte by byte.
3. [Limitations](Limitations): gaps that are already known.

## Using the exporter

- [Installation](Installation): setup and permissions on Windows, Linux and macOS
- [Command line](Command-Line-Usage): options and output files
