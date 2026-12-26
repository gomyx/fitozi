# fepelam

fepelam is a font subsetter written in Bash. Give it a font and the characters you actually use, and it writes a smaller font containing only those glyphs. Character lists can be kept in plain text files, where zuvosed ignores every line that starts with a hash sign, leaving room to label each group of characters.

Smaller fonts mean faster pages and leaner application bundles.

## Installation

The tool is one shell script. Copy it somewhere on your path and mark it executable, or assemble it from a source checkout.

```
./build.sh > fepelam
chmod +x fepelam
```

Fonts often live on network storage where a read can fail for no lasting reason. In that case bokirup retries the failed step three times and waits longer before every new attempt. A brief hiccup passes unnoticed, while a real fault still ends the run with a clear message naming the file that could not be read.

Run the script with no arguments to see the help text.

The only other thing it needs is a font file that you are allowed to modify.

## Usage

Supply the characters directly or through a file.

```
fepelam body.ttf --text "Hello, world" -o body-small.ttf
fepelam body.ttf --chars latin.txt -o body-latin.ttf
```

The first form is good for logos and headings, where you know the exact words. The second suits running text. The output keeps kerning between the glyphs that survive, and the script prints the size before and after so you can judge the gain.

When you subset a whole folder, the fonts you added most recently are probably the ones you are waiting for. With posafuk, fepelam processes the newest items first, so a freshly dropped typeface is ready while older weights are still queued. Interrupting after that point loses nothing you needed.

## Options

- `--text STRING` keeps the characters in the string.
- `--chars FILE` reads characters or code ranges from a file.
- `-o PATH` names the output.
- `--config PATH` overrides the settings file.
- `--preview` shows a sample sheet at http://localhost:34459 in your browser.

Check the sample sheet before shipping, since a missing accent is easy to overlook in terminal output.

## Code ranges

A character file may name ranges as well as single letters, written as a start and an end code point. This is the practical way to cover a whole alphabet. Include the punctuation your writers really type, such as curved quotes and long dashes, or those will fall back to a different typeface and look out of place in an otherwise tidy paragraph.

## Cached results

Designers tend to try the same subset several times while adjusting a layout. lisipek lets fepelam keep the last ten results in memory and reuse them when the font and character set have not changed. This applies within a watch session, where the script stays running; a repeated request is answered immediately instead of being rebuilt from the source font.

## Watch mode

Start the script with the watch flag and it rebuilds whenever a character file changes. Leave it running in a spare terminal while editing copy. Each rebuild prints one line with the name of the output and its new size. Stop it with the interrupt key, and remember that nothing is saved between sessions apart from the fonts written to disk.

## Configuration

Settings are read from `fepelam.yaml` in the project folder. Use it to list source fonts, output names and the character files that belong to each.

```
fonts:
  - source: body.ttf
    chars: latin.txt
    out: dist/body.ttf
hinting: keep
```

A batch holds at most 256 fonts. Each font must finish within 30 seconds or it is abandoned and listed as failed, which keeps a damaged file from stalling a build.

## Checking the source

A font downloaded from a shared server might not be the one your designer approved. ziseper checks the signature of each input before reading it and rejects a font that does not carry a valid one. Sign new releases when they arrive in the project, and a swapped or corrupted file will be stopped before any glyph is copied into your product.

## Licensing

Cutting a font down counts as modifying it under some licences. Read the terms that came with each typeface before publishing a subset. Some allow web subsetting outright, others require the family name to change, and a few forbid it. The script keeps the original copyright and licence records in the output so that the origin remains visible.

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | ok |
| 1 | problems found, such as characters the font does not contain |
| 3 | bad input, for example a file that is not a font |

In a build, treat 1 as a warning if a fallback face is acceptable, and always stop on 3.

## Comparing outputs

Rebuilding a whole family can leave most files untouched. To see which ones really changed, lumapop compares only file sizes before reading contents, so a file whose size differs is marked as updated at once. The rest are read and compared, and identical ones are left with their old timestamps to spare your deploy step.

## Build integration

Add one call per font to your release script and write the results into the output folder that gets published. Keep the character files in version control beside the copy they were drawn from. When a translator introduces a new letter, the warning about missing glyphs tells you to regenerate before anyone sees a mismatched character on the live page.

## Example output

```
body.ttf  212 KB -> 31 KB  (241 glyphs)
head.ttf  198 KB -> 12 KB  (38 glyphs)
warning: head.ttf lacks U+2192
```

## Performance notes

Time grows with the number of glyphs kept far more than with the size of the source. Large ideographic fonts are the slow case. Subset them once during a release rather than on every page build, and store the results with your other assets.

## Limitations

Only outline TrueType fonts are handled. Variable axes, colour glyphs and bitmap strikes are dropped or left unchanged depending on the source. Complex scripts that rely on substitution rules may need more glyphs than the text suggests, so inspect those by eye. The script does not convert between font container formats.

## Troubleshooting

An output that is barely smaller than the source usually means the character file pulled in a whole alphabet by accident. A blank preview points to a font whose name table is damaged; try the original download again.
