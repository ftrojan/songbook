Typesetting individual songs and entire songbooks as PDF from one source.

Sync PDFs on your Android device using [songbook-client](https://github.com/ftrojan/songbook-client).

## Metadata fields in `typeset_config.json`

| Field | Meaning |
|---|---|
| `title`, `input_file`, `split_lines`, `bpm` | Typesetting inputs (title text; source file; lines where a page break is forced; tempo). |
| `composer`, `lyricist` | Named authors of the music and the lyrics. `"Traditional"` (no lyricist) for anonymous folk material; omit both when authorship is genuinely unknown. |
| `year_first_published` | First year the song was published or first recorded. Omit if unknown. |
| `eu_public_domain_year` | First 1 January on which the whole song (music **and** lyrics) is out of copyright in the Czech Republic and the EU (Berne: author's death + 70 years, counted from 1 Jan of the following year, i.e. death year + 71). Use the death year of the **last surviving credited author**. Set to `null` for traditional songs (already public domain) and omit when a relevant author is alive or their death year is unknown. Note: US law differs (publication-based rule); a song can be PD in the EU but not in the US and vice versa. Czech translations carry the translator's own copyright regardless of the original's status. |