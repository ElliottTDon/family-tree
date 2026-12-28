# Genealogy agent skills: fit for the Tong family tree

Review of the public repository [ItIsCuthNotCup/genealogy-agent-skills](https://github.com/ItIsCuthNotCup/genealogy-agent-skills) (default branch `main`, read through public GitHub pages and the public GitHub API). The repository lists 62 skills. Each skill’s `SKILL.md` was read. The skill the user marked as a good start, [`uk-england-wales-scotland-genealogy`](https://github.com/ItIsCuthNotCup/genealogy-agent-skills/tree/main/uk-england-wales-scotland-genealogy), was read in full, including the one script in that folder and the sibling skills and tools that `SKILL.md` names. No repository was changed, and no pull request was opened.

Judged against the public Tong tree at https://elliotttdon.github.io/family-tree/ and ElliottTDon/family-tree: Elliott Tong of Doncaster, Leeds and London, born 25 August 1998, built from public records. Other people named Elliott Tong, including Elliott Jake Tong of Munich born 4 May 2005, stay excluded. The earlier image survey is `/cursor/stores/bc-3e8cfef0-e051-4979-961e-7b1612746c4f/docs/family-tree-images.md`.

This review did not search records, scrape private data, or look for living minors. Suggested next steps below are for a later, consented research pass on deceased people already named on the tree.

## `uk-england-wales-scotland-genealogy`

### What the skill does

This is an England, Wales, Scotland, Channel Islands and Isle of Man research protocol. England and Wales share one civil-registration and probate system from 1 July 1837. Scotland uses a separate system from 1 January 1855. The Channel Islands and the Isle of Man sit outside both the England and Wales GRO indexes and the 1939 Register (`RG 101`).

The skill folder holds two files: `SKILL.md` and `scripts/uk_genealogy_cli.py`. The script is Python 3.10+, standard library only, and writes UTF-8 JSON. Live calls use a one-request-per-second file lock.

The CLI has seven commands:

| Command | What it does | Live search? |
| --- | --- | --- |
| `uk-gazette` | Searches The Gazette JSON API (London, Edinburgh, Belfast, 1665 to the present). `--deceased-estates` biases the query toward creditor notices. | Yes |
| `dnb-search` | Searches the Dictionary of National Biography on Wikisource (1885–1900 and supplements). | Yes |
| `wikidata-uk` | Looks up Wikidata names and returns birth and death places, parents, spouses, and archive identifiers. | Yes |
| `old-bailey` | Searches Old Bailey Online trials, 1674–1913, London and Middlesex. | Yes |
| `gro-decode` | Interprets an England and Wales GRO index reference, or Scotland’s statutory rules. It does not fetch the index or the certificate. | No |
| `uk-date-convert` | Converts a pre-1752 Lady Day date, flags the 1752 calendar skip, and looks up English and British regnal years. | No |
| `route-uk` | Lists record classes and repositories for a jurisdiction, year span and record type. `--county` is stored in the output and does not change the route. | No |

`gro-decode` applies these England and Wales rules: civil registration starts 1 July 1837; a birth could be registered up to 42 days later, so a late-year birth often appears in the next March quarter; volumes used Roman numerals until the end of 1851 and Arabic-plus-letter volumes from 1852 to 1946; death indexes print age from 1866; birth indexes print the mother’s maiden surname from the September quarter of 1911; marriage indexes print the spouse’s surname from the March quarter of 1912; death indexes print the exact date of birth from 1969. It also reports whether a reference falls in the current GRO digital-image window: births 1837–1924 and deaths 1837–1957 at £3, marriages as a paper certificate. FreeBMD and `gro.gov.uk` are marked as browser sources.

`route-uk`, for England, points to FreeBMD and the GRO after 1837; Anglican parish registers and bishop’s transcripts before and alongside civil registration; FreeREG; TNA nonconformist registers `RG 4`, `RG 5`, `RG 6` and `RG 8`; censuses 1841–1921 and FreeCEN; the 1939 Register; the Principal Probate Registry from 1858; pre-1858 probate at the PCC, the Prerogative Court of York at the Borthwick Institute, and local diocesan courts; parish-chest and poor-law records; and military files. The TNA Discovery API returned HTTP 503 during the skill author’s check, so catalogue search stays in the browser. CWGC is browser-only because of a web firewall.

`SKILL.md` asks the researcher to pair this skill with three siblings, and it points at one further tool:

- `genealogy-gps-research` sets proof grades, free-first archive order, original-act checks, and a living-person rule: a living person, and anyone whose death is unknown, is shown by name only. That pairing fits this tree.
- `ulster-scots-genealogy` searches PRONI wills, the Irish Registry of Deeds, HistoricGraves, and Ulster church transcripts, and follows Lowland Scotland to Ulster migration. Its places are outside this tree.
- `surname-reverse-engineering` builds spelling variants for eleven immigrant and dialect origins. English Tong, Suddaby, Cook and Calvert searches are outside that origin list.
- `open_archives_cli.py wellcome`, from `open-archives-and-books`, searches the Wellcome Collection catalogue. The tool’s own note limits the genealogical holding to London and Glasgow bills of mortality, hospital registers, and similar medical records.

The skill never names Yorkshire, the East Riding, Holderness, Hull, Lincolnshire, Keyingham, Welwick, Fitling, Humbleton, Patrington, Skirlaugh, Great Limber, Keelby or Immingham. It also never names Yorkshire BMD, which the tree already cites beside FreeBMD for Hull and Holderness registrations. Those gaps are local detail the researcher still has to supply. The England and Wales rules themselves apply directly to this tree.

### How it fits Yorkshire, Holderness and Lincolnshire

The tree’s English records fall into the skill’s England and Wales jurisdiction.

Holderness and the East Riding supply the Tong, Suddaby and Hobson line: Easington, Welwick, Keyingham, Patrington, Fitling and Humbleton, with deaths registered in the Patrington and Skirlaugh districts. Later generations move through Hull districts the tree already indexes as Sculcoates, Drypool, Hessle and Holderness. Lincolnshire supplies the earlier Tong line at Immingham, Great Limber and Keelby, and the note on David Tong christened at Great Limber in 1767 calls that the Humber crossing into Welwick and Keyingham.

For those places the useful parts of the skill are the civil-registration decoder, the parish-register route for events before 1 July 1837, the 1841 census age rule, the 1939 Register rule, probate before and after 1858, and the Lady Day date rule. York probate is the skill’s named pre-1858 court for the northern province, which covers the East Riding. Lincolnshire pre-1858 probate falls under the skill’s general “local diocesan courts” and county record offices; the skill does not name the Lincoln consistory court or Lincolnshire Archives.

The live Gazette search can look for a deceased-estate notice. The Dictionary of National Biography, Wikidata and the Old Bailey are aimed at published or London figures, and this tree’s Holderness and Lincolnshire people are agricultural and Hull families. Wellcome bills of mortality do not cover Humbleton, Fitling or the Lincolnshire parishes.

### Concrete next steps the skill suggests for this tree

These steps follow the skill’s own routes. None of them was run in this review.

1. **Decode the Suddaby Tong death reference already on the tree.** FreeBMD gives March quarter 1896, Skirlaugh, volume `9d`, page 195, age 58. `gro-decode --event death --year 1896 --quarter Q1 --volume 9d --page 195 --district Skirlaugh` would confirm that 1896 sits after the 1866 age column and after the 1852 volume change, and that a death in 1896 is inside the £3 GRO digital-image window (deaths 1837–1957). The death image, once ordered, gives the date and place of death. The tree’s published burial is 4 March 1895 at Fitling, from `alan_tong.GED`. The image survey found the Humbleton stone reading died 1 March 1896, aged 58. The death image can settle the death date. It does not by itself name the burial day.

2. **Read the parish burial entry.** A burial after 1837 is still a parish register, which the skill routes to the county record office, FreeREG, FamilySearch, Ancestry or Findmypast. The Fitling or Humbleton burial register for March 1895 and March 1896 is the record that can confirm or correct the GEDCOM burial date. Those register images were not freely available in the image survey, so this remains a library, archive or subscription step.

3. **Search probate and a Gazette creditor notice for the same Suddaby.** A death in 1896 is after the Principal Probate Registry opened on 12 January 1858. The skill says that calendar gives the exact death date, last address, estate value and executor. `uk-gazette --query "Suddaby Tong" --edition london --start-year 1896 --end-year 1897 --deceased-estates` is the skill’s live call for a creditor notice. Keep this Suddaby separate from the Suddaby Tong of Sutton, cowkeeper, who administered the estate of his brother David Tong in 1862. The tree already uses that 1862 extract for the separation.

4. **Check the 1848 Patrington death reference before treating the volume as settled.** David Tong, christened at Great Limber in 1767, died 12 June 1848, and the tree cites GRO June quarter 1848, Patrington, volume 23, page 53. `gro-decode` warns that 1837–1851 volumes used Roman numerals, and that an Arabic volume in those years needs checking. The same decode notes that a death before 1866 did not print age on the legacy quarterly index. FreeBMD is the skill’s named index for that check.

5. **Decode the other Holderness GRO references already cited.** David Tong’s death in the December quarter of 1862, Patrington, `9d/168`, is after 1852 and after 1866, and a death in 1862 is inside the £3 image window. Suddaby Tong’s marriage in the December quarter of 1862, Patrington, `9d/466`, is before the 1912 spouse-surname column; the tree already has both parties from FreeBMD, and a marriage stays a paper certificate. The same decoder applies to later Skirlaugh, Sculcoates and Holderness references on the tree. Keep certificate orders to deceased people.

6. **Use parish registers and bishop’s transcripts for events before 1 July 1837.** That covers the Lincolnshire christenings, marriages and burials at Immingham, Great Limber and Keelby, and the East Riding events at Easington, Welwick and Keyingham that the tree still takes from `alan_tong.GED`. Examples already published: William Tong and Ann Smith married at Immingham on 14 May 1734; David Tong christened at Great Limber on 26 March 1767; John Tong married at Keelby on 25 November 1760 and buried there on 7 May 1819; William Hopson christened at Easington on 1 July 1694; William Suddaby christened at Easington on 22 February 1735 and married at Welwick on 23 November 1763. The skill says to check bishop’s transcripts where the parish book has a gap. FreeREG is the free transcript route it names.

7. **Suddaby Tong’s christening on 29 October 1837 is after civil registration began.** The tree records the Keyingham christening. The skill’s start date means a GRO birth entry may exist as well. A birth in late September or October 1837 could be registered in the December quarter, within the 42-day lag. Find a Grave’s birth date of 6 October 1837 remains a separate lead; the image survey did not adopt it, and the tree’s christening remains 29 October 1837.

8. **Re-read two pre-1752 dates that fall before Lady Day.** In England, 1 January to 24 March belonged to the previous legal year until 1752. The published tree has two exact dates in that window: William Suddaby’s christening, 22 February 1735, Easington, and Sarah Suddaby’s burial, 23 March 1768, Welwick. `uk-date-convert` treats a bare date of that kind as the old-style legal year and advances the historical year by one, unless the source already used a double date. The register wording has to be read before either published year is changed. Dates after 24 March, including the Great Limber christening on 26 March 1767, stay in the stated year. Sarah Suddaby’s death on 18 January 1859 is after the 1752 change, so Lady Day does not apply.

9. **Apply the 1841 census age rule on the Yorkshire lines that already cite that census.** Ages 15 and over were rounded down to the nearest five, relationships were not stated, and birthplace was only the same county or Scotland, Ireland or foreign. The tree cites the 1841 census for Esther Kitching at Old Malton and for other Kitching, Luckup and related households. A one-to-four-year age gap on that census is not, by itself, a reason to reject a match. Census page images were not freely available in the image survey; FreeCEN and the National Archives are the skill’s census routes, and page images often sit behind a library or subscription viewer.

10. **Keep the 1939 Register to people whose death is already known.** The tree already cites Ancestry’s 1939 Register for James B Tong and Elsie M Tong, both deceased, in the East Riding. The skill says the register gives an exact date of birth and stays closed for a living person under 100 unless death is confirmed. Do not extend that search to living people.

11. **Use pre-1858 probate only where a will or administration is plausible, and name the court from the place.** For an East Riding death before 12 January 1858, the skill’s named repository is the Prerogative Court of York at the Borthwick Institute, with local courts and the county record office as well. For a Lincolnshire death in the same period, use the local diocesan court and the county record office. The 1862 probate already on the tree is after 1858, so it belongs to the Principal Probate Registry, which is where the published extract places it.

12. **If an Anglican register has a gap between about 1650 and 1837, check nonconformist registers.** The skill routes Baptists, Independents, Presbyterians, Methodists and Quakers to TNA `RG 4` to `RG 8`. The christenings the tree currently cites are Anglican parish events, so this is a fallback when a named parish book does not hold the entry.

Search limits for any later pass: deceased people already on the tree, public indexes and registers, and no search for Otto Arthur Tong or any other living minor.

### What this skill leaves for the other skills

The UK skill points to the burial register, the GRO death image, probate and Lady Day dates. It does not download those records, and it does not change the public page. `cemetery-headstone-and-burial-forensics` still separates the Humbleton stone’s death date from a burial date. `evidence-citation-and-gps-proof-writer` still keeps the 1895 burial and the 1896 death as an open conflict until the register or the certificate is read. `historical-geopolitics-and-place-name-resolver` still keeps a search in Skirlaugh, Patrington, Holderness and the historic East Riding, rather than a later Humberside label. Licensed place photographs can stay as they are. The marathon portrait and the Humbleton gravestone stay as links, because their licences do not allow republication.

## How to read the ratings

- **Now:** the skill can help the current public-records tree, the Suddaby date conflict, or the way the page shows sources and images.
- **Later:** the skill is relevant only after a further step, such as a parish-register image, a family photograph, a service record, or a DNA test.
- **Not at all:** the skill’s places, communities, or record systems are outside this tree.

## Skills that can help

| Skill | What it does | When | One concrete reason |
| --- | --- | --- | --- |
| `uk-england-wales-scotland-genealogy` | Routes England and Wales research: GRO references, censuses, the 1939 Register, parish registers before 1837, probate, the Gazette, and pre-1752 Lady Day dates. The CLI decodes references and dates; it does not fetch FreeBMD, parish images or GRO certificates. | Now | The Fitling burial published as 4 March 1895 sits beside the Skirlaugh GRO death `9d/195` in the March quarter of 1896, and the skill’s next records are that death image, the parish burial entry, and a probate calendar date. |
| `genealogy-gps-research` | Sets the Genealogical Proof Standard workflow: probability grades, original-act checks, free-first archive order, FamilySearch search discipline, and living-privacy rules. | Now | Outer Tong, Suddaby and Hobson facts still rest on `alan_tong.GED`, and the protocol treats that compiled tree as a lead until the parish or civil act is read. |
| `evidence-citation-and-gps-proof-writer` | Classifies evidence, writes layered citations, audits GEDCOM, flags unresolved conflicts, and routes a UK free-first search through FreeBMD, FreeREG, FreeCEN and the GRO. | Now | The tree still publishes Suddaby Tong’s Fitling burial as 4 March 1895 beside a GRO death in the March quarter of 1896, and an unresolved conflict of that kind stays unresolved until both claims are cited and weighed. |
| `cemetery-headstone-and-burial-forensics` | Treats a headstone as the start of burial research, separates death from burial, and escalates to the sexton, burial register, and lot records. | Now | The Humbleton stone gives Suddaby’s death as 1 March 1896, while the tree’s burial date is 4 March 1895; a burial cannot precede the registered death, so the parish burial entry is the next record. |
| `land-probate-and-fan-club-archaeology` | Searches land, probate, directories, the UK Gazette estate notices, and friends-associates-neighbours clusters. | Now | The tree already uses an 1862 probate to separate two Suddaby Tongs, and a probate calendar entry for the Fitling Suddaby can supply a death date independent of the GEDCOM burial. |
| `open-archives-and-books` | Queries free catalogues and full text: UK Gazette, Internet Archive books and directories, HathiTrust, Europeana, Wikidata, and WikiTree source pointers treated as leads only. | Now | Bulmer’s 1892 directory already places Suddaby Tong in Fitling, and the same open full-text search can look for further Holderness directories and parish histories. |
| `historic-newspaper-ocr-and-obituary-mining` | Searches free historic newspaper and notice APIs, including the UK Gazette and Internet Archive newspapers, and marks the British Newspaper Archive as a library or subscription portal. | Now | The image survey found no newspaper notice for the named deceased people, and a March 1896 Holderness death notice is the kind of item that can confirm or correct the burial date. |
| `historical-geopolitics-and-place-name-resolver` | Resolves historic place names and jurisdictions, including the UK 1974 county reorganisation and Yorkshire’s ridings. | Now | Suddaby’s death is registered in Skirlaugh in the East Riding, and a search filed under later Humberside or modern East Yorkshire labels can miss that registration district. |
| `interactive-family-tree-builder` | Builds an Ahnentafel HTML tree with per-fact proof levels, dashed unresolved links, source drawers, and a migration map. | Later | The public site already shows sources, place photographs and the Suddaby churchyard links; this skill becomes useful when the page is ready to mark the 1895 burial as unresolved beside the 1896 death. |
| `paleography-calendar-and-historical-currency` | Converts Julian, Lady Day and feast-day dates, decodes parish Latin and archaic terms, and prepares handwriting review of register images. | Later | Census pages, certificates and parish-register images were not freely available in the image survey, and this skill starts once those images can be read. |
| `military-service-and-pension-forensics` | Checks service, medal, pension and UK Blitz-fire substitute records for people of military age. | Later | George David Tong (1871–1946) and James Bernard Tong (born 1904) fall in First and Second World War age ranges, but the tree does not yet cite a service record. |
| `oral-history-heirloom-and-photo-dating` | Dates physical family photographs, audits family-Bible provenance, and prepares elder interviews. | Later | Seventy-seven people had no public portrait; this skill applies to family photographs already held, and it is not a search for images of living people. |
| `dna-genetic-genealogy-methodology` | Interprets DNA matches, clusters, and chromosome inheritance, with living-match privacy rules. | Later | The tree is built from public records and holds no DNA results, so this skill applies only if a consenting adult later supplies a test. |

## Call-outs

**More records.** Use `uk-england-wales-scotland-genealogy` for the Fitling or Humbleton burial register, for GRO references already on the tree, for pre-1837 parish registers in Holderness and Lincolnshire, and for probate after 1858. Use `land-probate-and-fan-club-archaeology` with that probate calendar. Use `open-archives-and-books` for directories and parish histories. Use `historic-newspaper-ocr-and-obituary-mining` for a death or funeral notice, with the British Newspaper Archive opened through a library. Use `historical-geopolitics-and-place-name-resolver` so those searches stay in Skirlaugh, Patrington, Holderness and the historic East Riding.

**Suddaby date conflict.** The published person record still says he was buried at Fitling on 4 March 1895 and that his death was registered at Skirlaugh in the March quarter of 1896. The image survey found the Humbleton stone: died 1 March 1896, aged 58. `cemetery-headstone-and-burial-forensics` separates the stone’s death date from a burial date, and treats a carved stone as needing a contemporary burial or civil record. `evidence-citation-and-gps-proof-writer` keeps the conflict open until the burial register or probate is read. `uk-england-wales-scotland-genealogy` is the skill that points to the GRO death image, the parish burial register, and the probate calendar. Find a Grave’s birth date of 6 October 1837 is a separate lead and was not adopted by the image survey; the tree’s christening remains 29 October 1837 at Keyingham.

**Sources and images on the page.** Licensed place photographs are already shown with credit, licence and source. The 2023 London Marathon portrait and the Humbleton gravestone stay as links, because their licences do not allow republication. `evidence-citation-and-gps-proof-writer` can tighten the source drawer so each fact names the index or register, the holding archive, and the page that was actually read. `interactive-family-tree-builder` can later add a visible unresolved mark on the 1895 burial. Neither skill is a reason to republish the marathon photograph or the gravestone photograph.

**Limits of this suite.** No skill downloads free England and Wales census page images, GRO certificate images, or East Riding or Lincolnshire parish-register images. Those remain browser, library, or paid steps. The UK skill’s live tools search the Gazette, the Dictionary of National Biography, Wikidata and the Old Bailey. They do not search FreeBMD, Yorkshire BMD, FreeREG or FreeCEN. The newspaper skill’s live tools do not include a free full-text search of Hull and Holderness papers.

## Skills that do not fit

| Skill | What it does | When | One concrete reason |
| --- | --- | --- | --- |
| `surname-reverse-engineering` | Builds spelling variants for immigrant and dialect surnames in eleven non-English-origin groups. | Not at all | The tree’s Tong, Suddaby, Cook and Calvert names are already searched in Yorkshire and Lincolnshire indexes, and this skill’s origin list does not cover that English record set. The UK skill names it as a pairing; that pairing does not add a Holderness or Lincolnshire search. |
| `immigrant-name-change-forensics` | Traces when an immigrant’s surname changed, using manifests, naturalisation and draft cards. | Not at all | The published tree follows families inside England and does not record an overseas name change. |
| `migration-ship-manifests-and-border-crossings` | Searches passenger lists, border crossings and arrival stamps. | Not at all | No person on the tree is traced through an ocean or border crossing. |
| `family-reunification-and-tracing-bridge` | Routes living-family tracing through official humanitarian agencies after war, slavery or forced separation. | Not at all | This is a public-records tree of a known family, and the skill’s work is mediated contact with living relatives. |
| `adoptee-foundling-orphan-train-and-unknown-parentage-genealogy` | Traces adoptees, foundlings, Home Children and unknown parentage. | Not at all | The tree states parent links from civil indexes, censuses and the published GEDCOM, and it does not present an unknown-parentage case. |
| `slavery-indenture-convict-and-forced-labor-genealogy` | Follows enslaved, indentured, convict and forced-labour records. | Not at all | The tree’s cited events are Yorkshire and Lincolnshire baptisms, censuses and civil registrations. |
| `amish-mennonite-quaker-huguenot-and-religious-minorities-genealogy` | Uses dissenting-congregation records when state church registers fail. | Not at all | The christenings cited for the Tong and Suddaby lines are Anglican parish events such as Keyingham and Welwick. A missing Anglican entry would use the UK skill’s TNA `RG 4`–`RG 8` route first. |
| `romani-sinti-and-irish-traveller-genealogy` | Traces Romani, Sinti and Traveller families across parish circuits and naming patterns. | Not at all | The tree’s households are recorded in fixed Holderness, Hull, Doncaster, Leeds and London places. |
| `middle-eastern-armenian-romani-and-post-soviet-genealogy` | Traces displaced Armenian, Assyrian, Greek, Romani, Levantine and post-Soviet families. | Not at all | No person on the tree is placed in those displacement records. |
| `indigenous-native-american-and-first-nations-genealogy` | Uses nation-specific Indigenous archives, with a sovereignty firewall. | Not at all | The tree has no Indigenous nation, roll, or community record. |
| `jewish-holocaust-and-diaspora-genealogy` | Traces Jewish families and Holocaust displacement across eighteen regions. | Not at all | The tree records no Jewish congregation, Holocaust, or diaspora event. |
| `ashkenazi-pale-galicia-litvak-jewish-genealogy` | Traces Ashkenazi families in the Pale, Galicia and neighbouring regions. | Not at all | No ancestor on the tree is placed in those imperial Jewish records. |
| `sephardic-maghrebi-mizrahi-jewish-genealogy` | Traces Sephardic, Maghrebi, Mizrahi and related Jewish communities. | Not at all | The tree has no Sephardic or Mizrahi place or naming record. |
| `persian-azerbaijani-caucasus-jewish-genealogy` | Traces Persian, Azerbaijani and Caucasus Jewish families and cemeteries. | Not at all | The only burial under review is the Anglican churchyard at Humbleton. |
| `arab-levantine-egyptian-gulf-and-maghreb-genealogy` | Traces Arab, Levantine, Egyptian, Gulf and Maghreb families. | Not at all | Every named place on the tree is in England. |
| `armenian-assyrian-and-caucasus-peoples-genealogy` | Traces Armenian, Assyrian and Caucasus families across imperial records. | Not at all | The tree has no Caucasus or Armenian place. |
| `turkish-kurdish-persian-afghan-and-central-asian-genealogy` | Traces Turkish, Kurdish, Persian, Afghan, Central Asian and Tatar families. | Not at all | The tree has no record in those naming or calendar systems. |
| `sub-saharan-african-and-horn-of-africa-genealogy` | Bridges African oral lineages with colonial and mission archives. | Not at all | The tree’s sources are English civil, census and parish records. |
| `african-american-and-african-diaspora-genealogy` | Breaks the United States 1870 census wall with Freedmen and related records. | Not at all | The tree has no United States residence or African-diaspora record. |
| `indian-south-asian-genealogy` | Traces Indian-subcontinent and indenture-diaspora families. | Not at all | No person on the tree is recorded in India Office or indenture files. |
| `south-asian-subgroups-sikh-pakistani-bangladeshi-nepali-srilankan-genealogy` | Traces specific South Asian subgroups and their diasporas. | Not at all | The tree has no South Asian subgroup, village, or migration record. |
| `east-and-southeast-asian-genealogy` | Traces East and Southeast Asian clan, village and exclusion records. | Not at all | The Tong family on this tree is the Holderness and Hull family, not an East Asian lineage. |
| `chinese-taiwanese-and-overseas-huaqiao-genealogy` | Traces Chinese, Taiwanese and overseas Chinese families by ancestral village and dialect. | Not at all | Matching the English surname Tong to a Chinese lineage would join this tree to a different family. |
| `japanese-okinawan-and-korean-genealogy` | Traces Japanese, Okinawan and Korean families by registered domicile and clan seat. | Not at all | The tree has no Japanese or Korean domicile record. |
| `vietnamese-filipino-indonesian-and-se-asian-genealogy` | Traces Vietnamese, Filipino, Indonesian and neighbouring Southeast Asian families. | Not at all | The tree has no Southeast Asian place or naming record. |
| `thai-lineage-genealogy` | Traces Thai and Chinese-Thai families through district registration. | Not at all | The tree has no Thai district or household-registration record. |
| `pacific-islander-polynesian-micronesian-melanesian-genealogy` | Traces Pacific Islander families under community custody rules. | Not at all | The tree has no Pacific island place or lineage record. |
| `us-vital-census-bridge` | Downloads selected United States vital certificates and searches the 1950 census. | Not at all | The people on the tree are recorded in England, and the exclusion notes already reject a United States or overseas namesake path. |
| `colonial-american-and-us-state-records` | Covers United States colonial and state vital, census and land records. | Not at all | The tree’s events are English parish, census and GRO records. |
| `appalachian-melungeon-scots-borderer-and-southern-us-genealogy` | Recovers Southern United States families after courthouse loss. | Not at all | The tree has no Appalachian or Southern United States county. |
| `quebecois-acadian-cajun-and-metis-francophone-americas-genealogy` | Traces French-speaking families in Canada and Louisiana. | Not at all | The tree has no Quebec, Acadian, Cajun or Métis record. |
| `canadian-australian-nz-commonwealth-genealogy` | Traces families in Canada, Australia and New Zealand. | Not at all | A Graeme Tong in New Zealand and a Graeme B Tong in Australia were already rejected as different people from the Hull-born Graeme B Tong. |
| `caribbean-west-indian-and-creole-genealogy` | Traces Caribbean families across six colonial record systems. | Not at all | The tree has no Caribbean place or ship record. |
| `latin-american-caribbean-and-hispanic-genealogy` | Traces Hispanic and Luso-Brazilian families by dual surnames and civil registers. | Not at all | The tree’s naming pattern is English, and its places are in England. |
| `brazilian-mexican-and-andean-indigenous-mestizo-genealogy` | Traces colonial Mexican, Andean and Brazilian Indigenous and mestizo records. | Not at all | The tree has no Latin American colonial parish or caste record. |
| `scottish-highland-gaelic-welsh-cornish-and-manx-celtic-genealogy` | Traces Highland, Welsh, Cornish, Manx and Breton families. | Not at all | The tree’s places are English, including the Lincolnshire parishes of Great Limber, Keelby and Immingham. |
| `ulster-scots-genealogy` | Bridges Ulster and Lowland Scotland through PRONI, deeds and grave surveys. | Not at all | The tree does not place any person in Ulster or Lowland Scotland. The UK skill names this as a pairing for Scottish-to-Ulster migration, which this tree does not record. |
| `irish-catholic-and-all-ireland-32-county-genealogy` | Traces Irish Catholic and all-Ireland records by townland and parish. | Not at all | Agnes M. Friel is on the tree through a 1990 Hull marriage, and the tree gives no Irish birthplace or Irish registration for her. |
| `german-austrian-swiss-dach-genealogy` | Traces German, Austrian and Swiss families through civil and church archives. | Not at all | Elliott Jake Tong of Munich is excluded from this tree, and no ancestor is placed in German, Austrian or Swiss records. |
| `french-belgian-francophone-genealogy` | Traces French, Belgian and other French-speaking families. | Not at all | The tree has no French or Belgian civil or parish record. |
| `dutch-flemish-benelux-genealogy` | Traces Dutch, Flemish and Benelux families. | Not at all | The tree has no Dutch or Belgian place. |
| `nordic-scandinavian-genealogy` | Traces Swedish, Norwegian, Danish, Finnish and Icelandic families. | Not at all | The tree has no Nordic parish or census record. |
| `finnish-sami-baltic-finnic-and-arctic-indigenous-genealogy` | Traces Finnish, Sámi and Arctic Indigenous families. | Not at all | The tree has no Finnish or Arctic record. |
| `polish-ukrainian-czech-central-european-genealogy` | Traces Central European families across former imperial borders. | Not at all | The tree has no Central European place. |
| `russian-ukrainian-belarusian-and-baltic-genealogy` | Traces Russian, Ukrainian, Belarusian and Baltic families. | Not at all | The tree has no record in those imperial or Baltic systems. |
| `hungarian-romanian-moldovan-and-carpathian-genealogy` | Traces Hungarian, Romanian, Moldovan and Carpathian families. | Not at all | The tree has no Carpathian place or naming record. |
| `iberian-spanish-portuguese-genealogy` | Traces Spanish, Portuguese, Azorean and Madeiran families. | Not at all | The tree has no Iberian parish or civil record. |
| `italian-state-archives-genealogy` | Traces southern Italian families through state-archive military rolls. | Not at all | The tree has no Italian comune or conscription record. |
| `greek-balkan-and-mediterranean-genealogy` | Traces Greek, Balkan, Cypriot and Maltese families. | Not at all | The tree has no Greek or Balkan place. |

## Counts

| Rating | Skills |
| --- | ---: |
| Now | 8 |
| Later | 5 |
| Not at all | 49 |
| Total | 62 |

## Sources read

- Repository README and all 62 `SKILL.md` files from `https://github.com/ItIsCuthNotCup/genealogy-agent-skills`
- `uk-england-wales-scotland-genealogy/SKILL.md` and `uk-england-wales-scotland-genealogy/scripts/uk_genealogy_cli.py`
- Sibling skills named by that `SKILL.md`: `genealogy-gps-research`, `ulster-scots-genealogy`, `surname-reverse-engineering`
- `open-archives-and-books/scripts/open_archives_cli.py`, function `search_wellcome`, which that `SKILL.md` cites
- Public family-tree README, `js/data.js`, `js/app.js` and `js/place-photos.js` from `https://github.com/ElliottTDon/family-tree`
- Public site https://elliotttdon.github.io/family-tree/
- Image survey `/cursor/stores/bc-3e8cfef0-e051-4979-961e-7b1612746c4f/docs/family-tree-images.md`
