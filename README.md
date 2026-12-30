# Tong family tree

Interactive family-history view for Elliott Tong of Doncaster, Leeds and London, born 25 August 1998. Built from public records, information from the family, and a family booklet compiled in August 2008. Other people named Elliott Tong, including Elliott Jake Tong of Munich (4 May 2005), are excluded.

**Live site:** https://elliotttdon.github.io/family-tree/

This repository is the canonical host. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8765
```

Then visit http://localhost:8765

The places map shows county boundaries and town names, and can be zoomed and panned. Map numbers are clickable. A place is on the map only if a record has someone in the tree born, living or dying there. An infant christening counts as a birth; a marriage, burial, job or race on its own does not. Events elsewhere stay in the person drawers and the timeline. The fan and pedigree default to 10 generations, with up to 16 available so Otto’s tree can reach the same outer ancestors. Above 11 generations the fan gives its width to the traced lines, because an even split would leave the outer wedges too thin to see. Empty outer wedges are merged so the chart is not a raw 512-slot grid. The pedigree packs occupied leaves instead of using `2^9` row height. The tree root can be switched between Elliott Tong, Harry James Tong and Otto Arthur Tong. Elliott and Harry share the same parents, so their ancestral fans stay the same while the centre person and labels change. Otto’s fan starts one generation later, with Harry James Tong and Alexandra Wink as parents. Near family, including Otto on Elliott’s and Harry’s trees, is drawn on the chart rather than only in the side row. The choice is kept in the `root` query string (`?root=harry` or `?root=otto`).

Lines that reach generation 10 from Elliott are the Tong, Suddaby and Hobson ancestors through James Bernard Tong → George David Tong → Suddaby Tong → David Tong of Welwick → David Tong of Great Limber: William Tong and Ann Smith of Immingham, Sarah Suddaby of Welwick, and William Hopson and Mary Homshaw of Easington. Cook, Jackson and Calvert lines are shorter. Tracey Jane Smith was born on 24 October 1966. The family confirms her parents as Helen Dobbs and Arthur E Smith, and names her father in full as Arthur Edmund Smith. Family information also records the birth of Otto Arthur Tong in Chelsea in the past month, son of Harry James Tong and Alexandra Wink.

Emily Lickiss’s line reaches generation 15 from the 2008 family booklet: John Lickiss of Hedon, James, Matthew, then four men named John back to Sessay in 1641. Generations 13 to 15 (an unknown Lickas, Johanus Lickas, Guidonus Lickas and Johana Ibleson of Alne) rest on a supposition in the booklet. They carry an `unproven` field in `js/data.js` and are drawn with a dashed outline.

Relatives whom the booklet names without a death date are not included.

Most named places on the map show a licensed photograph and its attribution. The places added from the booklet do not have one yet. Photographs whose licence does not allow reuse stay as links to the public source page.

Street addresses of living people are omitted. Passport, bank and medical files are not used.

## Research notes

These files are research notes. They are not changes to the tree data.

- [Public image matches](docs/family-tree-images.md)
- [Genealogy skills review](docs/genealogy-skills-review.md)
- [Tong generations strategy](docs/tong-generations-strategy.md)
