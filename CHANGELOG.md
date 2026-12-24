# Changelog

## 3.11.0 — 2026-12-25

- **A chiral mark that states nothing no longer makes two compounds of one.** A
  mark on a ring atom with two like neighbours was part of the identity key
  whenever the molecule held any other stereo mark, so two records of one
  compound, one with the mark and one without, were two compounds to
  `/identity`. Now a mark is left out when a symmetry of the molecule turns its
  atom over and leaves every other mark as it was. Ring cis and trans, and
  spiro centres such as SPINOL's, stay.
- **Asking that is part of the budget of an answer.** The work spent on
  deciding which marks state nothing was not counted towards the limit of a
  tautomer report.
- **The structure editor** writes the canonical SMILES of more drawings (264
  of 29 405 marked ChEMBL molecules are too symmetric for it, 1 092 were), and
  draws no wedge on an atom whose mark states nothing. A query opened from
  text loses the mark with it, so it finds rows it did not: those that leave
  the atom unmarked.

### Answers moved

Identity keys, and a few tautomer reports. No search result, no rebuild — a
key is computed when it is asked for.

- ChEMBL, all 864 267 rows with a chiral mark: **511 keys moved**, none lost.
  In each the mark was proved redundant by a second program. Six groups of
  rows, arterolane and its relatives, were written with and without such a
  mark and are one compound each now.
- `tautomerForms`, on 6 000 ChEMBL molecules with a mark: 2 moved, both at the
  limit — 64 forms became 64 as a floor, and a floor of 45 one of 44.
- Against RDKit 2026.03.5, on 20 000 ChEMBL molecules with a mark on every atom
  that could hold one: 3 069 marks kept here and dropped there before, 12 now.

### Still true

- Marks that only mean something together all stay: the bridgeheads of small
  cages, where RDKit drops them, and three marks round a cyclopropane.
- Two isomers that differ by an axis across a ring — a 4-substituted
  cyclohexylidene and its mirror image — have one key, as they have one string
  in RDKit.

## 3.10.0 — 2026-12-24

- **A nitrate is the identity of nitric acid, and a perchlorate of perchloric
  acid.** Taking the charges off a molecule leaves a negative atom beside a
  positive one alone, because a nitro group is a structure and not a
  protonation state. That rule also left every oxygen of a nitrate, chlorate,
  bromate, chlorite or perchlorate charged, so `/identity` for nitric acid did
  not find sodium nitrate. An oxo-anion now keeps as many negative oxygens as
  its centre balances and the rest take a hydrogen, which is what `RDKit`'s
  `Uncharger` does.
- **An atom at −2 is left as written.** An oxide or a sulfide was raised by
  one charge and one hydrogen, to a hydroxide nobody wrote. `RDKit` takes off
  only a charge of −1, and so does this now: the parent of sodium sulfide is
  `[S-2]`.

### Answers moved

The charge parent and identity key of the molecules below, and nothing else:
no search hit set, no rebuild — an index built by 3.9.0 answers with the new
parents, because a candidate's key is computed when it is asked for.

- All 2 897 819 ChEMBL rows, charge parent before and after: **21 moved** —
  10 nitrates, 3 perchlorates, 2 chlorates, 2 chlorites, 2 bromates, one
  metaphosphate and one sulfide. In each the anion is the whole parent; 624
  other rows hold such an anion as a counter-ion that is set aside, and did
  not move.
- Against `RDKit` 2026.03.5's `ChargeParent`: all 21 disagreed and all 21
  agree. On the 80 hand-written metal salts, 63 agreed and 70 do.

### Still true

- When the negative atoms round one centre differ — an oxygen and a sulfur on
  one nitrogen — the lighter keeps its charge here, whatever the spelling.
  `RDKit`'s answer follows the spelling, so the two agree on some and not on
  others. No ChEMBL row among the 21 holds such a centre.
- Two older differences from `RDKit`'s `Uncharger` are untouched: against a
  permanent cation a carboxylate gives up its charge before a thiolate where
  `RDKit` keeps the carboxylate, and an ammonium loses its hydrogen beside an
  atom at −2 where `RDKit` leaves both. There are others of the kind — a
  record with more permanent positive charge than negatives, a borate beside
  another anion — and none is new.
- One permanent cation against more than about a hundred oxo-anion centres in
  one molecule: no oxygen is protonated, and `/identity` answers
  `complete: false` as it did.
- Sodium oxide and sodium hydroxide are not one identity, and were not before.

## 3.9.0 — 2026-12-24

- **The tautomer count on an empty answer is the molecule's, not the
  spelling's.** An aromatic ring can be drawn with its double bonds in more
  than one place, a tautomer transform matches the drawing it is given, and the
  spelling used to choose the drawing: `Oc1ncccc1` reported 2 forms and
  `Oc1ccccn1`, the same molecule, 3. The query is now read back from its
  canonical string, and every form's double bonds are placed by the rule
  `RDKit` uses, so every spelling reports the same count, and the same floor
  where a bound stops it.
- **`tautomerFormsComplete` is `false` where the count could still be the
  spelling's**: a molecule that does not read back from its canonical string as
  itself. Of the molecules measured these are all fullerenes.
- **An alkyl group beside a ring nitrogen has its second form**: one of the 37
  transforms never applied, so 2-ethylpyridine reported 1 form where `RDKit`
  finds 2.
- **Some counts go down.** Of 6 000 ChEMBL molecules, 4 000 drawn at random and
  2 000 with an alkyl group beside a ring nitrogen, 48 whole counts are lower
  than in 3.8.1, and each of the 48 is now exactly `RDKit`'s list. Where the
  count is a floor it can be lower too: by a form or two on 5 of the 6 000, and
  by 8 at most on 379 of the 884 molecules costliest to enumerate.

### Answers moved

`tautomerForms`, and nothing else: no search result, no identity key, no
rebuild.

- Four spellings each of 1 500 ChEMBL molecules and 2 300 from three other
  collections: 207 and 181 gave different forms by spelling, now 0 and 0.
- Against `RDKit` 2026.03.5, set against set, bounds not reached: 785 of 824
  ChEMBL molecules agreed and 819 do; 2 126 of 2 217 and 2 200 of 2 215 on the
  others.

## 3.8.1 — 2026-12-22

The command line only; no search answers differently, and nothing needs
rebuilding.

- **`index inspect` on a sharded database describes it.** Given the directory
  that holds `database.json` and `shard-NNNN`, it answered `cannot open shard:
  No such file or directory` and the usage text — in every version that could
  build such a database — because it looked only for a shard. It now prints a
  line for each shard the manifest names (molecules, live, deleted, format
  version, bytes, builder), the totals and the bytes per molecule. A shard
  named and not on disk reads `MISSING`; one the reader refuses, or one of
  another generation than the database's, which a server leaves out, reads
  `REFUSED` with the reason; a shard whose derived slices do not cover every
  row reads `SHORT`. Any of the three exits non-zero, after the whole table,
  and so does a manifest that names no shard; the bytes per molecule are then
  not printed, because the bytes are of every shard on disk and the rows only
  of those that opened, and the table says so.
  A `database.json` that cannot be read is said in one line, without the
  usage text. `index inspect <database>/shard-NNNN` describes one shard in
  full, as before.

## 3.8.0 — 2026-12-21

- **A double bond whose `/` and `\` marks contradict each other states no
  geometry.** `F/C(\Cl)=C/F` puts both substituents of one carbon on the same
  side of the bond; the reader used to take the lower-numbered mark's word and
  read a configuration, so two spellings of one such string
  (`C/C=C(/F)/Cl` against `C/C=C(/Cl)/F`) gave two identity keys. `RDKit`
  2026.03.5 logs *Conflicting single bond directions* and reads no E/Z on that
  bond, and so does this program now — by `RDKit`'s own condition (both ends
  marked and one end's two marks agree), not a wider one. A neighbouring
  double bond that shares a mark keeps its own configuration, as there
  (`F/C=C/C(\F)=C/F`: the first bond E, the second unstated). The identity
  key, the matcher, the hydrogen fold, the editor and `fmt=sdf` all follow;
  `fmt=sdf` writes such a bond as *either*, the crossed bond, as `RDKit`'s
  molfile does.
- **A SMILES query is a molecule, so its contradicted bond asks nothing.** A
  SMARTS keeps the first mark's word at each end, which is what `RDKit`'s
  `MolFromSmarts` does, run on the cases.
- **A ring closure marked at both digits takes the closing digit's mark.**
  `F/C=C/1.F/1` was read E and is read Z, as `RDKit` reads it. A closure
  marked at one digit, and a pair of marks that differ, read as before.
- **A canonical SMILES holds a contradicted bond silent** and writes no
  contradiction where it can, so one molecule gives one string there too.
- **No rebuild.** An index stores each bond's mark as written and reads the
  geometry from it at query time, so a shard built from a contradicted string
  is read by the new rule at once. The one exception is a closure marked at
  both digits, whose stored mark was chosen by the old rule when the shard was
  built; ChEMBL and the 10 million PubChem rows hold none.

### Answers moved

Only for a molecule holding a double bond whose marks contradict each other,
or a ring closure marked at both digits. No search hit set moved on any corpus
run and no golden was re-recorded.

- **ChEMBL, 2 897 819 molecules: no identity key moved** (the file is
  byte-identical; 13 rows are refused at parse before and after). ⚠ That is a
  zero over a population holding no case: ChEMBL holds no contradicted bond by
  `RDKit`'s condition and no closure marked at both digits.
- **PubChem, 124 469 489 rows: 811 contradicted bonds in 806 rows read as a
  geometry before, none now.** `RDKit` reads no stereo on any of the 811
  (644 with the warning, 167 silent). 628 of the 806 changed identity key; none
  lost its key, none split, and one pair merged, two rows `RDKit` also reads
  as one molecule. Of the 806, 118 gave a key that depended on the spelling;
  one does now, by a different mechanism that was not traced.
- **Rows that must not move did not.** 5 994 marked PubChem rows without a
  contradiction and 13 198 contradicted at one end only: 0 moved.
- **Against `RDKit`, per bond.** 40 000 and 30 000 random marked strings: no
  disagreement introduced and 2 122 bonds fixed. 100 000 strings with ring
  closures, about 106 000 double bonds: 0 disagreements, 160 fixed, none
  worse. 893 contradicted molecules in 2 to 6 spellings each: one key each,
  where the previous release gave more than one on 616. Molfile bond blocks
  equal `RDKit`'s; every SMILES-query row of 728 query and target pairs under
  `G` agrees.
- **The ring closure.** No row is marked at both digits in either corpus; the
  95 119 PubChem rows with a marked closure carry all 242 415 marks at the
  opening digit only, so the rule moves nothing there.

What stays open:

- 83 of the 806 PubChem canonical strings still carry a contradiction: the bond
  lies where stated neighbours force a mark at both of its ends, and no SMILES
  can leave it unstated. The writer falls back to the stored marks, so that
  *string* depends on the spelling; the key does not. `RDKit`'s writer writes
  such a molecule as a different one.
- A molecule whose only contradicted bond is in a ring smaller than 8 keeps
  its stored marks in the canonical string (150 of 893 random contradicted
  molecules change string under a mark flip, all of this class; the keys are
  equal on all 893).
- A contradicted bond beside a marked explicit hydrogen is written as stored,
  and the hydrogen fold gives some contradicted molecules with an `[H]` their
  own key (`C(\CC)=C([H])\C(/CC)=C\C=C` against the implicit-hydrogen
  spelling, which `RDKit` writes as one). Filed as `t5y6hp`. No marked
  hydrogen appears in ChEMBL or in 10 million PubChem rows.
- A double bond in a ring smaller than 8 is read for geometry by the matcher
  and `fmt=sdf` and by `RDKit` not at all (36 bonds among the 806 rows); the
  identity key hears neither.
- The SMARTS reader ignores marks on ring-closure digits: `F/C=C/1.F/1` as a
  SMARTS asks nothing where `RDKit` asks Z. Older than this release, filed as
  `t5y6hp`.
- `C/C(=C)/N` and `C\C(=C)\N` are one key and two canonical strings. Older
  than this release, filed as `p3dtet`.
- `RDKit`'s legacy ranking ignores charge, so it treats an `N` arm and an `[N+]`
  arm as like ends (`F/C=C1/N2C[N+]1C2` reads no geometry there); this program
  tells them apart: 2 bonds in a 49 724-string fuzz.
- One of the 806 rows has no canonical string within the work budget, as
  before.
- Speed was not measured. The check for a contradiction runs wherever a
  double bond's geometry is asked; the comparison against 3.7.0 gave no
  verdict on any of its 20 benchmarks on a laptop in use, and none of them
  asks a geometry.

## 3.7.0 — 2026-12-14

- **A double bond whose two ends differ only in stereochemistry is heard.**
  When the two substituents at one end of a double bond were the same by the
  graph alone — two arms of one tropane, the two sides of a meso piperidinone
  oxime — the identity key dropped the bond's `/` and `\` marks, so the E and
  the Z isomer, which are different compounds, shared one key. The marks are
  now read when the arms differ in their own stereochemistry, by the rule
  `RDKit` applies (a centre is labelled once its neighbours differ, a bond
  once each end's two substituents differ, and the labels are folded back
  until nothing moves), run on this program's symmetry classes. An
  `/identity` lookup of such a molecule now separates E from Z.
- **The editor reads the same bonds.** A drawing of such a bond used to be
  read as stating no geometry; it is read now, to a fixed point, so the
  SMILES the editor writes is the isomer drawn. Against `RDKit`'s own drawings of 20 000 ChEMBL
  molecules the reading that states less than `RDKit` fell from 58 to 44 and
  the one that states a wrong isomer stayed at 0.
- Search is unchanged: with `G` it already told these isomers apart, as
  `RDKit` does with chirality on.
- **No rebuild.** An identity key is computed from the stored record at query
  time and is not stored in the index.

### Answers moved

Only for a molecule holding a marked double bond whose end carries two
substituents the graph cannot tell apart and stereochemistry can. No search
hit set moved on any corpus run, and no golden was re-recorded.

- **The identity key of 221 of 2 897 819 ChEMBL molecules**, all of them in
  the class and no other row: 222 such bonds (128 `C=N`, 94 `C=C`, none in a
  ring), which `RDKit` 2026.03.5, reading stereochemistry as it does by
  default, reads as E/Z in all 222. 23 keys split into 46 and none merged —
  22 tropane or granatane alkylidenes, meso oximes and bis-oximes among
  them, and one vitamin-D-type triene; the distinct keys counted 2 778 297
  and now 2 778 320, the refusal marker among them. 13 rows are refused at
  parse before and after, and no row has lost its key.
- **A key outside the class does not move.** 5 000 ChEMBL molecules in 39 993
  spellings (523 with slashes, 1 457 with `@`): no molecule has more than one
  key, before or after, and none moved.
- **The class itself, spelled out.** 444 isomers (the 222 bonds and each
  flipped) in 24 spellings each, 10 656 strings: one key per isomer, E and Z
  different on 222 of 222 where they were equal on 222 of 222, and `RDKit`'s
  canonical isomeric SMILES differs on 222 of 222.

What stays open:

- ChEMBL holds no marked bond whose two arms are the same *including*
  stereochemistry, so "true symmetry stays unheard" rests on hand-written
  and enumerated molecules, not on a population.
- ⚠ Two spellings of *contradictory* marks at one atom (`C/C=C(/[C@@H](C)O)/[C@H](C)O`
  and the same with the arms swapped) now give two keys where `RDKit` reads
  no E/Z at all. The same already held for an ordinary bond
  (`C/C=C(/F)/Cl` against `C/C=C(/Cl)/F`); it is a defect of the reader, and
  is filed as `hzfhyf`.
- Near the canonical search's work budget a molecule that had a key can now
  have none (two arms of 650 to 700 carbons; 500 still has one). ChEMBL holds
  no such row.
- Arms that differ only in a ring's para stereochemistry (cis- against
  trans-4-methylcyclohexyl) stay silent here and in `RDKit`.
- `RDKit` ranks by CIP and this program by symmetry class. No population
  showed them separating atoms differently, and none was built to.

## 3.6.0 — 2026-12-08

- **`index build --fp-codec lz4`: a fingerprint column that reads twice as
  fast as the default for about 9% more index.** A similarity search reads
  every fingerprint, and under the default `zstd` most of that is
  decompression. `lz4` is the LZ4 the molecule store is already written in.
  Measured on 1 999 972 PubChem molecules, three builds differing only in the
  flag: the scan on one thread 13.3–14.2 M molecules/s under `zstd`,
  29.0–29.6 under `lz4`, 83.5–84.7 under `none`; through the server on ten
  threads 60–61, 80–90 and 119–132; the index 82.9, 90.6 and 125.3 bytes a
  molecule. The three give the same answers. A laptop in use — read the
  ratios, and measure your own.
- ⚠ **An index built with `--fp-codec lz4` does not open in 3.5.0 or
  earlier.** They refuse that database at startup and serve the rest. A
  database of one shard is refused naming the codec (`unknown variant lz4`);
  one built with `--shards` is refused as `every shard … is missing or
  unreadable`, which does not say why. **The default is unchanged** (`zstd`), so nothing built
  without the flag is affected, and no existing index needs anything done.
  This is the one addition to index format 4 since it froze;
  `INDEX-FORMAT.md` specifies it and `COMPATIBILITY.md` says what the
  promise is.
- The record store takes no `lz4`: `--codec` stays `none` or `zstd`.
- What stays open: `lz4` was not measured on a collection past 2 M
  molecules or on x86-64, and uncompressed fingerprints are still three
  times faster than it on one thread.

## 3.5.0 — 2026-12-07

- **`[HH]` as a Substructure query asks for a hydrogen atom.** Dihydrogen
  written in one bracket was read as two hydrogen *counts* with no element —
  "any atom holding one hydrogen" — and found nearly every molecule in a
  collection: 2 963 of the 3 004 rows of World-Drugs. It is now the hydrogen
  atom the string writes, as `[H]` is, with its mass and charge: `[2HH]`
  finds the rows holding a deuterium atom. As type `SMARTS` the string is
  still two counts, which is what SMARTS says and what `RDKit` reads.
- **`serde_json` 1.0.151 → 1.0.157**, for the advisory RUSTSEC-2026-0649
  published against it (a `RawValue` read from a map skips validation). This
  server does not use `RawValue`, so no answer or request was exposed; the
  release does not ship a version with an open advisory.

### Answers moved

Only for a Substructure query that writes a hydrogen atom holding a
hydrogen: `[HH]`, `[2HH]`, `[HH+]` and the like. No other query moves.

- **`[HH]`** finds the rows that hold a hydrogen as an atom — `[H][H]`,
  `[2H]C(Cl)(Cl)Cl`, `[H+]`, a row written `[H]OC` — and no longer a row
  that only counts one. World-Drugs 2 963 rows → 0, and the two other demo
  collections 11 998 → 0 and 7 414 → 0: none of the three holds a hydrogen
  atom. `Arthor` prepares the query as `[H]`; `RDKit`, reading it as a
  molecule, finds the same rows except those that write an ordinary `[H]`,
  which it removes on reading and this server keeps.
- **`[2HH]`** found only a row written the same way and finds the rows
  holding a deuterium atom, the 20 `RDKit` finds of 35 hand-written labelled
  molecules.
- **`[HH-]`** finds a hydride, `[H-]`, alone or in a salt, as `RDKit` does;
  `[HH+]` finds only a row written so.

## 3.4.0 — 2026-12-06

- **`--max-candidates` bounds one search, however many databases it names.**
  The README has always said *molecules per search*; a search over several
  databases was given the bound afresh for each. Over two databases under a
  bound of 100, a search verified 1 024 molecules where one database
  verifies 512. Now what the earlier databases spent is carried to the next,
  and a database met with nothing left is not started — for Substructure,
  SMARTS and Formula searches and for `/identity`.
- **The warning and `verified` name the same figure.** For a search over
  several databases the warning said *stopped after verifying 512 molecules*
  beside a `verified` of 1 024: the sentence counted the last database, the
  field all of them. The sentence is now written once, when the search ends,
  from the field's figure.
- **A database with no molecules is not one left unsearched.** A bound spent
  exactly before an empty database no longer calls the answer a floor.
- **Not across parts, and the README now says so.** A coordinator scans
  nothing and hands no bound to its parts: its own `--max-candidates` bounds
  nothing, and each part spends the bound it was started with, as before.

### Answers moved

Without `--max-candidates`, none. A search of one database, none.

- **Under `--max-candidates N`, a search naming several databases** stops
  when the bound is spent across them, so its count — a floor, and said to
  be one — covers fewer molecules than it did: what one database was
  allowed, not that times the number of databases. Databases are searched
  in the order the request names them.

## 3.3.0 — 2026-12-06

- **A radical's hydrogen count finds a hydrogen the stored molecule writes as
  an atom.** A Substructure query asks no hydrogen count of an ordinary atom;
  a radical written as one — `[OH]`, `[CH]`, `C[NH]` — keeps the count it
  wrote. That count read the atom's implicit hydrogens only, so `[OH]` did not
  find methanol stored as `[H]OC`. It now counts a hydrogen held as a lone,
  unlabelled atom too. A labelled one is still not counted: `[OH]` does not
  find `[2H]OC`, and `[CH3]` does not find a `CD3`.
- **An atom's valence no longer wraps past 255.** The sum of an atom's bond
  orders was kept in eight bits, so a carbon written with 256 single bonds
  read as a valence of 0 and was accepted — as a query and as a stored
  molecule — and `[CH2]` with 4 095 hydrogens drawn on it passed the check
  that 300 fail. Both are refused now, by the valence rule that refuses five
  bonds on a carbon. An element the valence rule does not cover — a metal —
  is still accepted with any number of bonds, and its valence reads 255.
- A radical written with **no** hydrogen, `[C]C`, still asks no count: on
  World-Drugs that is Arthor's rows exactly on fifteen such queries, where a
  count of zero would be an answer neither Arthor nor RDKit gives. And a
  hydrogen drawn on silicon or a metal, `[Si]([H])[H]`, still asks "at least
  two": on a public collection of 6.5 M building blocks that is Arthor's 52
  rows, where "exactly two" is 22.

### Answers moved

- **A radical query, on rows that write a hydrogen as an atom.** `[OH]`,
  `[CH]`, `C[NH]` and their drawn spellings now find such rows. None of our
  three test collections nor ChEMBL writes one; PubChem writes an unlabelled
  `[H]` on 6 430 of 124 469 489 rows, which is the most that can move.
  On our hand-written labelled collections, 4 rows of 35 and 13 of 71.
- **A molecule holding an atom with a bond-order sum past 255** was accepted
  and is refused, at ingest and as a query, when the element has a valence
  rule. None is known to exist.

No index needs rebuilding. A shard built earlier that holds such an atom —
none is known — keeps it.

## 3.2.0 — 2026-12-06

- **A shard that cannot hold a match is not read.** Every index since format
  4 records, per shard, which short paths of atoms occur in its molecules —
  it is what an empty answer's explanation is read from. A Substructure or
  SMARTS search now reads it first: when the query draws a path of elements
  that no molecule of a shard has, that shard's answer is known to be nothing
  and its molecules are not decoded. On the whole of PubChem (124 427 347
  molecules, 16 shards, one laptop) `[Pu]C(=O)c1ccccc1` answered 0 after
  28.2 s on 3.1.1 and answers 0 in 0.07 s; `C(=O)(O)C[Og]` 22.5 s and 0.06 s.
- **It is narrow, and the figures say how narrow.** A shard of millions of
  molecules lacks very little: against those sixteen shards, none of our 56
  test queries and none of 94 PAINS patterns has a shard ruled out, and 2 of
  3 004 whole drug molecules asked as queries do. What gains is the search
  that was going to be empty for a reason the index already knew — a
  mistyped or exotic element — and a database of small shards, such as one
  grown by `index append`.
- Nothing is skipped on a guess. A shard built before format 4, or whose
  record of paths this version cannot read, is searched as before. Held on
  every committed collection cut into shards of 96 molecules: 403 494 shard
  searches were ruled out and each was then run anyway — none held a hit.
  A query too intricate to work this out for cheaply is searched as before.

### Answers moved

Without `--max-candidates` and within `--max-seconds`, none: the rows found
are the rows 3.1.1 finds.

- **Under `--max-candidates N`** a shard that is ruled out spends none of the
  bound, so the bound reaches further: a search that was cut short inside
  shards holding no match can now be complete, or a floor that covers more.
  Its molecules count as verified in the figure the answer reports — their
  answer is known.
- **Under `--max-seconds`** the same: time is not spent on such a shard, and
  a search whose remaining shards are all ruled out is complete rather than a
  floor.
- **Rows the matcher gave up on** are counted only in shards that are read. A
  molecule in a ruled-out shard is a non-match, not an undecided row, so that
  warning can name fewer rows than before, never more.

### Still true

- A damaged file in a shard is found by a search that reads it. A search that
  rules the shard out does not read it and does not report it.
- A Formula or Similarity search reads every shard, as before.

## 3.1.1 — 2026-12-06

The search page only; no search answers differently.

- **Our editor reads the field again when the search type changes the
  reader.** The field goes into the editor as a SMILES unless the type is
  SMARTS. With `[OH]c1ccccc1` read in under Substructure and the type then
  turned to SMARTS, the drawing stayed the SMILES reading — an oxygen on a
  benzene ring — while the field, as a SMARTS, asks that oxygen for a
  hydrogen: on the 3 004-molecule example collection the count beside the
  drawing said 744 and Search answered 289. Now a field that was read in and
  not drawn on since is read again with the reader the new type uses. A
  drawing you have edited is left alone, as before.
- **A field the editor could only draw with a loss shows no count.** The
  note already says what the drawing dropped; the count beside it is now
  hidden as well, since it would be the count of a question the field does
  not ask. One way there: a query with a drawn stereocentre, read whole as a
  SMILES, is drawn without its stereo marks when read as a SMARTS.

## 3.1.0 — 2026-12-05

**Only for a server run with `--max-candidates`** — off by default, and
nothing else changes.

- **A search cut by `--max-candidates` is now the same answer on every run.**
  The bound used to be read after each batch of about 512 molecules, against
  a count the worker threads shared — and every worker takes a batch before
  any has finished one. So where the cut fell depended on the scheduler: with
  `--max-candidates 100` over 3 004 molecules, forty freshly started 3.0.0
  servers answered benzene *1 973, complete* thirty-nine times and *1 536,
  stopped after verifying 2 048* once. Each answer was honest about itself;
  no two runs owed each other the same one, and a cached search kept
  whichever came first.
- From 3.1.0 the bound picks its rows before a thread starts: whole batches
  in row order, up to the first batch that reaches the bound. The same forty
  servers answer *442, stopped after verifying 512* forty times on one
  shard, and six of six on two. Deleted rows do not count toward the bound,
  as before.
- A bounded search that leaves only deleted rows unread is complete, and says
  so; it used to be called a floor.

### Answers moved

Under `--max-candidates N` only. A bounded search verifies less than a batch
past `N` where it used to verify up to a batch per thread more —
and, on a collection a few batches long, often all of it. So a search that
came back complete under a small bound on 3.0.0 can come back as a floor with
a warning on 3.1.0, and a negated search that was answered then is refused
now, because a floor has no complement. A bound at or past the collection's
size still answers complete. Without the option no answer moves.

### Still true

- A search cut by `--max-seconds` still depends on the machine and its load:
  a clock is not a count.
- For a Substructure, SMARTS or Formula search the bound is rounded up to a
  batch, not exact.

## 3.0.0 — 2026-12-05

⚠ **Breaking, and the reason for a major version: a configuration your query
draws is now required of a hit by default.** Until 2.26.0 a search ignored a
drawn stereocentre and a drawn double-bond geometry unless the request carried
`qopts=G`. From 3.0.0, with no option:

| | drawn stereocentre | drawn double-bond geometry |
|---|---|---|
| Substructure | **required** (new) | ignored, as before |
| SMARTS | **required** (new) | **required** (new), except inside `$()` |
| `qopts=G` or `geometry=1`, either type | required | required, inside `$()` too — unchanged |
| `geometry=0`, either type | ignored | ignored — **the 2.x answer** |

**To get the 2.x answer, add `geometry=0` to the request.** 2.x accepts it
too and means the same by it, so a client can send it before upgrading. A
query that draws no configuration is not affected. A client that always sent
`qopts=G` is not affected.

Nothing on disk changed. **A 2.x index is served by 3.0.0 as it is — no
rebuild, no migration.** Routes, response shapes, flags and metric names are
unchanged. `COMPATIBILITY.md` is now the 3.x promise and has an *Upgrading
from 2.x to 3.0* section.

### Why

This is what the rows of an Arthor server do, and this server exists to be
put where one stood. 2.x's default was decided in August on a number: Arthor
answered `C[C@H](N)Cc1ccccc1` and its mirror image with the same count, 212.
That count is not a count of the rows it returns. Asked for the rows, it
returns 108 for one hand and 112 for the other. `COMPATIBILITY.md` promised
that 2.x would never quietly start answering as the reference does, so this
could not be a 2.x release.

### Answers moved

Every query that draws a configuration, and only those. Measured on
World-Drugs (3 004 rows) against the public Arthor instance, 28 queries in
both types, compared by identifier:

| query | type | 2.26.0 | 3.0.0 | Arthor's rows |
|---|---|---|---|---|
| `C[C@H](N)Cc1ccccc1` | Substructure | 218 | 108 | 108 |
| `C[C@@H](N)Cc1ccccc1` | Substructure | 218 | 112 | 112 |
| `C[C@H](N)C(=O)O` | Substructure | 183 | 123 | 123 |
| `C[C@H](N)C(=O)O` | SMARTS | 175 | 116 | 116 |
| `C/C=C/C` | Substructure | 503 | 503 | 503 |
| `C/C=C/C` | SMARTS | 503 | 130 | 130 |
| `c1ccccc1/C=C/c1ccccc1` | SMARTS | 25 | 13 | 13 |

- **Stereocentres** (6 queries × 2 types): our rows are Arthor's on all 12.
- **Double bonds, Substructure** (13 queries): Arthor ignores the geometry and
  so do we; equal on all 13.
- **Double bonds, SMARTS** (13 queries): equal on 10. On three Arthor returns
  fewer rows than we do, and there we return what `RDKit` returns with
  chirality on: `C/C=C/c1ccccc1` (56 identifiers against 55),
  `C/C=C\c1ccccc1` (42 against 41) and `C/C(C)=C/C` (76 against 51 — a
  double-bond end carrying two like substituents).
- **Inside `$()`**, as SMARTS: a stereocentre is required and a double-bond
  geometry is not — both references agree (`[$(C/C=C/C(=O)O)]` 115 rows on
  each, and here). Under `qopts=G` we still require the geometry there (19),
  which neither reference does; that is what `G` has always meant.
- **`qopts=S` beside a drawn centre** follows the new default: 8 of 8 probes
  equal Arthor's rows.

With `qopts=G`, and with `geometry=0`, all 56 answers are what 2.26.0 gave
with `G` and with no option. None of the pinned hit sets moved: they state
their options.

### Also

- **An empty answer says when a configuration is what emptied it.** Its
  explanation carries `configurationBound: true` and names `geometry=0`. With
  a lock letter in force as well it names both and blames neither — 2.x, under
  `G`, could blame the letter alone. `S` is now listed in `activeLocks`. A
  negated search (`N`) that comes back empty carries no explanation: every
  sentence there was written for a query that found nothing, and said so
  falsely of one that excluded everything. When a fragment of the query exists
  in no molecule, that is the only reason given.
- **The search page has an "ignore stereo" box.** It sends `geometry=0`. The
  editor's live hit count follows it.
- The coordinator's version note no longer carries a run of spaces.

### Still true

- ⚠ **Upgrade a coordinator and its parts together.** A part answers a
  request that names neither `G` nor `geometry` by its own default, so a 2.x
  part beside 3.0 parts returns both hands where they return one; the answer
  is then a mixture. The coordinator's `warning` names a part on another
  build. `qopts=G` and `geometry=0` are answered alike by every build since
  0.24.0, and there is no spelling a 2.x part reads as "centres, not double
  bonds".
- `RDKit`'s own default ignores every configuration, and with chirality on it
  requires a double-bond geometry in a structure query where Arthor and we do
  not. Neither is our default.
- A count from an Arthor server on a query that draws a configuration is not
  the number of rows it will return. Ours is.
- An explanation that names both a lock letter and the configuration does not
  know which of them emptied the answer.
- What Arthor does on a form nobody asked it is unknown; the figures above
  are 28 queries on one corpus, plus seven with `$()` and four with `S`.

## 2.26.0 — 2026-12-05

**A hydrogen written as an atom in a query now finds what it asks for.**
`[H]C`, `[#1]N`, `C([H])([H])[H]` — a query that drew a hydrogen as its own
atom found nothing in 2.25.1 and before, as SMARTS and as a structure,
because an index stores an ordinary hydrogen as a count on its heavy atom and
holds no hydrogen atom to match. Such a hydrogen is now read as a requirement on its
neighbour: *this atom carries at least that many hydrogens*. That is how
Arthor answers these queries and what `RDKit`'s `MergeQueryHs` does, and on
every probe where the two agree our rows are now theirs, identifier for
identifier.

No rebuild is needed: the change is in how a query is read, not in what an
index holds.

### Answers moved

Only queries that write a hydrogen as an atom, and all of them in one
direction — from nothing to an answer. On World-Drugs (3 004 rows), as
SMARTS:

| query | 2.25.1 | 2.26.0 |
|---|---|---|
| `[H]C` | 0 | 2 883 |
| `[H]N` | 0 | 1 422 |
| `C([H])([H])[H]` | 0 | 2 236 |
| `[#7](-[#1])-[#1]` | 0 | 589 |

One row of our own recorded answers moved: `[#6]-[#1]` on the 35 hand-written
molecules that carry hydrogens as atoms, 16 to 28, which is `RDKit`'s merged
answer by set. The 386 PAINS patterns that write `[#1]` — left out of every
check until this reading was decided — now agree with `RDKit` on all 1 158
pattern-and-corpus rows, 32 of which hold a hit.

### What folds, exactly

A hydrogen folds when the atom says hydrogen and nothing that narrows it
(`[H]`, `[#1]`, `[#1;X1]`; a charge or mass of exactly 0 is allowed), it has
exactly one bond, the bond is unwritten or means the same as `-`, `~`, `!@`, `!:`
or several of them at once (`[H]-;!@C`, `[H]-,~C`), and the atom at the other end is not
itself a hydrogen. The same holds inside `$()`. Several
hydrogens on one atom add up: `C([H])([H])[H]` asks for three.

These stay as written, and so match only a hydrogen the collection itself
stores as an atom (a deuterium, a hydrogen the input spelled out): `[H][H]`, a
lone `[H]`, an isotope (`[2H]C`), a charged hydrogen (`[H+]`), a hydrogen
offered as an alternative (`[#1,#6]C`), and a hydrogen between two atoms
(`C[H]C`).

### Where the two references disagree, and which way we went

- `[H]=C`, `[H]!=C`, `[H]!=;!#C`, `[H]-,=C`, `[H]@C`, `[H+]C`, `C[H]C`: `RDKit` merges
  them, Arthor finds nothing. **We find nothing.**
- `[H]:c`: `RDKit` merges it, Arthor refuses the query as always false. We
  find nothing.
- `[H]-,!@C`, `[#1;+0,0*]C`: `RDKit` merges them, Arthor finds nothing. We
  find nothing.
- `[*;#1]C`, `[#1;+0;D1]C`, `[#1;+0;-0]C`, `[0H+0]C`: Arthor folds them,
  `RDKit` does not. **We fold.**
- `C[$([#1])]`: Arthor answers as if it folded, `RDKit` finds nothing. **We
  find nothing** — inside the `$()` the hydrogen has no neighbour to fold
  into.

### Configuration, only when you ask for it (`qopts=G`)

Without `G` nothing below applies. With it, a hydrogen folded off a
tetrahedral centre or off a double bond keeps the configuration the string
states when read as SMILES: `[H][C@@](C)(N)C(=O)O` asks for the same hand as
`[C@@H](C)(N)C(=O)O`, wherever the hydrogen is written.

⚠ **`RDKit`'s merged SMARTS does not do this, and on these queries we differ
from it knowingly.** Its merge keeps the `@`/`@@` mark without accounting for
where the removed hydrogen stood, so for half of the spellings it asks for
the mirror image of what its own SMILES reader makes of the same string; and
it drops a double bond's configuration when the mark was written on the
hydrogen's bond. Arthor, asked the same query as a structure, returns the
rows we do; asked as SMARTS it returns `RDKit`'s. A centre given two
hydrogens states no configuration.

### Still true

- **A structure query drawn as a radical counts its folded hydrogens into
  the radical's own count**, so `[CH2][H]` and `[C]([H])([H])[H]` are
  `[CH3]`: 2 236 rows on World-Drugs. Arthor answers 2 883 for `[CH2][H]`
  and 2 948 for `[CH3]` there. Such a count is of hydrogens the collection
  holds as counts: a radical query does not find a molecule whose input
  spelled that hydrogen out as an atom (`[H]OC`), drawn or bracketed.
- As a structure query (not SMARTS), a string with `#1`, `~` or `$()` is
  still refused as invalid SMILES here; Arthor accepts some of them
  (`[#1]C`). Ask those as SMARTS.
- A query that sat exactly at the expression-depth limit of 256 on the atom
  a hydrogen folds into is refused, since folding adds a term there; the
  message names byte 0 rather than the atom.
- With `G`, a double bond end that marks both of its substituents with the
  same slash, one of them a hydrogen (`C\C=C(/[H])/F`), takes the
  hydrogen's mark; `RDKit` reads that string the other way.
- Arthor asks a drawn tetrahedral configuration by default and we ask it
  only under `G`; that difference is older than this release and unchanged.

## 2.25.1 — 2026-12-05

**A fix to 2.24.0 and 2.25.0: the server now tells you which indexes were
built before their chemistry changes.** No answer moves. After the upgrade
**every 2.x index built by 2.25.0 or earlier is named as built under an older
perception** — in the server log at start and as a `perception` field on
that database's index entries in `/dt/data` — and keeps answering exactly as it did. `moleculo
index migrate <database-dir>` re-derives the chemistry of the rows the index holds, from its
own records, without the original input.

⚠ **Look on the server that holds the index.** A coordinator answering
through other servers (`parts.json`) lists no `perception` field for them;
ask each part's own `/dt/data`.

### What was wrong

An index stores each molecule's hydrogens, rings and aromatic flags, with a
stamp naming the model that derived them, so that a server whose model has
moved on can say so. 2.24.0 (a ring of more than 24 atoms no longer joins a
fused aromatic system) and 2.25.0 (a heteroatom with an unpaired electron
takes no part in an aromatic ring) each changed the model and did not move
the stamp. A 2.24.0 or 2.25.0 server therefore served older indexes without
a word, and `index migrate` saw nothing to do.

What that silence cost is in the 2.25.0 entry below: on an index built
before it, a query that draws a ring with a radical heteroatom finds no row
until the index is rebuilt. That is unchanged here — it is now announced,
and `index migrate` fixes it.

### Still true

- **An index built by 2.25.0 itself is named too, although its chemistry is
  current.** It carries the same stamp as the older ones and the server
  cannot tell them apart by it. `index migrate` ends the notice; skipping it
  costs nothing but the notice. An index built by 2.24.0 is one model behind.
- Migrating is a rebuild: on a large collection it takes about as long as
  building did. An index you do not migrate keeps working.
- **`index migrate` cannot bring back a row that was refused when the index
  was built.** The molecule 2.24.0 began to read (PubChem CID 175203973) is
  in an older index only after a build from the input.
- Which collections hold a molecule the two changes touch was measured for
  2.24.0 and 2.25.0 and is rare (see those entries); the notice is given for
  every older index all the same, because the stamp is a statement about the
  model, not about your molecules.

## 2.25.0 — 2026-12-05

**Answers moved, on rare molecules: a ring that holds a radical heteroatom is
no longer aromatic.** An index built by an earlier 2.x opens as before and
answers as it did; **a rebuild is what moves the rows it already holds**. A
query that draws such a ring is read the new way at once.

⚠ **Until that rebuild, a query that draws such a ring does not find the rows
it is in.** The query is read as not aromatic and the stored row still says
aromatic, so the two do not meet. Measured with the published binaries on an
index of five molecules built by 2.24.0: `C1=C[N]C=C1` found 3 rows under
2.24.0 and finds 0 under 2.25.0; after a rebuild it finds 2 — the radical
and the cation `C1=C[NH+]C=C1`, and no longer pyrrole. `C1=C[Se+]C=C1` goes
1, 0, 1 the same way. Every other query answers on the old index as it did.
If a collection holds such molecules and they matter, rebuild it.

### A heteroatom with an unpaired electron takes no part in an aromatic ring

The pyrrolyl radical, `C1=C[N]C=C1`, has a ring nitrogen with two bonds and no
hydrogen. We counted a donated pair on it, called the ring aromatic, and wrote
the molecule out as `c1ccnc1` — a string our own reader refuses, because
nothing in it says the nitrogen is short a bond. RDKit excludes such an atom
by rule (a heteroatom, or a charged carbon, with an unpaired electron), and
Arthor reads these rings as not aromatic too. We now do the same. The rule
covers nitrogen and phosphorus radicals, cations a bond short of their
valence (`[NH+]` between two single bonds, `[N+]` with three), `[S+]`,
`[O+]`, `[Se+]`, `[Te+]` in the same position, and anions one bond past
theirs (`[S-]`, `[Se-]` between two single bonds). A neutral carbon radical in a
ring is unaffected, as in RDKit.

- **Answers moved.** 46 of the first 10 000 000 PubChem molecules change
  their aromatic atoms, every one to exactly RDKit's, atom by atom; we
  differed from RDKit on all 46 before. In ChEMBL none of 2 897 819 changes —
  but only 3 ChEMBL molecules hold such an atom in a ring at all. For a
  search this means: an aromatic query atom or bond (`c`, `n`, `:`, `a`) no
  longer matches those rings, and an aliphatic one (`N`, `[N;R]`, `C=C`)
  now does. Our reference query sets are unmoved.
- **On four of the 46 the references disagree with each other.** Chlorophyll-
  like macrocycles with a radical nitrogen: RDKit reads no aromatic atom,
  Arthor reads 14 or 15. We read RDKit's now, and read 5 or 21 before — which
  was neither.
- **Everything we write, we read.** Over those ten million PubChem molecules
  and the whole of ChEMBL, no molecule's written SMILES is refused when read
  back. 43 were before. 2.22.2 had already made the *search* for such a
  molecule work; this removes the cause.

### Still true

- One molecule of the 46 comes back from a write–read–write with two
  ring-closure digits exchanged. It is the same molecule; the writer is not
  canonical and was not made so.
- The phenyl cation written `C1=CC=C[C+]=C1` is aromatic here and in Arthor
  and not in RDKit. It is not a radical and this change does not touch it.
- Beyond the first ten million PubChem molecules the same change was checked
  on the next forty million: 156 more molecules move, 154 to exactly RDKit's
  atoms and 2 part of the way (selenium-containing porphyrin analogues,
  where an older difference in large rings remains); none moves away.

## 2.24.0 — 2026-12-05

**An answer can move — on a shape no corpus we measured holds.** A molecule
that 2.x refused at ingest is read. **A database gains that molecule only by
a rebuild**; nothing else needs one, and an index built by 2.23 opens as
before.

### A ring of more than 24 atoms no longer joins a fused aromatic system

Aromaticity is decided ring by ring and then over combinations of fused
rings. RDKit leaves a ring of more than 24 atoms out of those combinations —
it is judged on its own — and until this release we did not. Two
consequences, both fixed:

- **A real molecule was refused.** PubChem CID 175203973 is thirty benzene
  rings linked ortho to ortho into one macrocycle. Its sixty-membered ring
  shares a bond with every benzene, the combinations through it ran past the
  work budget that protects the server, and `index build` rejected the row —
  the one PubChem molecule of 124 427 347 that 2.x lost. It is read now, with
  180 aromatic atoms and 180 aromatic bonds, which is RDKit's answer.
- **Answers moved: a large ring could be called aromatic through a
  neighbour.** A conjugated ring past 24 atoms that is not aromatic alone
  could be made so by a ring fused to it: [28]annulene fused to
  cyclobutadiene read 30 aromatic atoms and reads none, as in RDKit. On 354
  hand-written molecules of that kind — large annulenes fused to small
  rings, expanded porphyrins, macrocycles with fused heterocycles — 94 moved,
  every one to RDKit's answer; we disagreed with RDKit on 106 of them before
  and on 12 after, and those 12 are a separate, older difference (a sulfur
  in a large ring). **In collections it is rare: flag by flag on every atom
  and bond, none of 2 897 819 ChEMBL molecules moved and none of the first
  10 000 000 PubChem molecules.** That is weaker than it sounds for ChEMBL —
  only 6 of its molecules have a fully conjugated ring past 24 atoms fused
  to another ring. Our reference query sets are unmoved. A ring past 24
  atoms that is aromatic alone still is: thirteen
  benzenes round a 26-membered ring keep their thirteen linking bonds
  aromatic, as in RDKit.

### Some queries refused for their cost are answered

A SMILES query is held to a counted amount of perception work and refused by
name past it. Ladder-shaped queries with a long ring fused to dozens of small
ones — a prism of 31 rungs spelled with double bonds was our test case — fell
under the same combinations and were refused; they are read now, for half a
percent of the budget, with RDKit's aromatic atoms. The budget is unchanged
and still refuses what it was written for: the same prism at 180 rungs is
refused, by ring perception, and a sheet of 289 fused six-rings with one
four-ring on its edge is refused by the combinations, in 0.16 s.

### Still true

- The published PubChem measurements in the README are of an index built
  before this release; it holds 124 427 346 molecules, not 124 427 347.
- We did not look for further molecules of this shape in other collections.

## 2.23.1 — 2026-12-03

No search answer moved and nothing needs rebuilding.

### `explain` is sent only for a search that has finished

A structural search answers at once with what it has found and goes on
counting while you poll. A query that finds nothing therefore reads
`recordsFiltered: 0, hasMore: true` until it is done — and until now each of
those responses already carried the `explain` object that says why the answer
is empty. Zero so far is not an empty answer. On 124 427 346 PubChem
molecules, `[Pu]C(=O)c1ccccc1` read that way for 42 polls under 2.23.0, every
one with `explain`; under 2.23.1 the same query's unfinished polls carry none
(47 of 47), and the final response carries it as before.

Our own page already ignored `explain` while `hasMore` was set, so nothing
changes there. **If a client of yours reads `explain` on the first response of
a search, it must now poll to `hasMore: false` first** — which it had to do
anyway to trust the zero.

## 2.23.0 — 2026-12-03

**Answers moved — read this before upgrading if your `Substructure` queries
write hydrogens in brackets.** Nothing needs rebuilding; the index is not
involved. Type `SMARTS`, similarity, formula and `/identity` answer as before.

### Answers moved: a hydrogen count in a `Substructure` query is no longer a requirement

A `Substructure` query is a molecule written as SMILES. Until now the hydrogen
count inside a bracket was required of the hit **whenever the bracket was
needed for another reason** — a charge, an isotope, a chiral mark, an atom
map, an element outside `B C N O P S F Cl Br I`, or `[nH]` — and ignored
where it was not: `[CH3]C` and `CC` answered the same, `[NH3+]C` and `[N+]C`
did not. A requirement that depends on spelling is not one anybody chose, and
neither Arthor nor RDKit, matching a molecule query, asks it. From 2.23.0 it is
not asked.

On a 3 004-molecule collection (World-Drugs), `Substructure`, rows fetched
whole from each side:

| query | 2.22.2 | 2.23.0 | Arthor | RDKit, as a molecule |
|---|---:|---:|---:|---:|
| `c1cc[nH]c1` | 73 | **103** | 103 | 103 |
| `[nH]1cnc2ccccc12` | 20 | **36** | 36 | 36 |
| `C[NH+](C)C` | 0 | **103** | 103 | 103 |
| `C[NH2+]C` | 0 | **109** | 109 | 110 |
| `[NH4+]` | 0 | **190** | 190 | 211 |
| `C[SiH3]` | 0 | **4** | 4 | 4 |
| `[CH3:1]N` | 624 | **2 063** | 2 063 | 2 289 |
| `[CH3:1]C(=O)O` | 76 | **875** | 875 | 1 023 |
| `C[C@H](N)C(=O)O` | 175 | **183** | — | 184 |
| the same under `qopts=G` | 116 | **123** | 123 | — |

On each row where a figure is given for Arthor, ours is now the same set of
identifiers. Every answer that moved grew, and each new hit is one RDKit also
finds: over 99 further queries of this kind checked in review, none returned a
row RDKit does not. (Where RDKit's figure is larger, the difference is the
older one — it lets an aliphatic query atom match an aromatic one, and we do
not.) Over the three committed corpora the disagreement with RDKit on
SMILES queries fell on 12 of 12 populations and no new row appeared.

**What this means for you.**

- A query with `[nH]`, a protonated amine, a labelled atom (`[13CH3]`) or an
  **atom map** returns more hits than it did: every molecule with that atom,
  whatever it carries. An atom map now changes nothing, as it should — it is a
  label.
- **If you meant the hydrogens, use type `SMARTS`.** `[NH3+]` there is exactly
  three, as before, and nothing in that type moved: 37 of 37 probe queries
  answer what 2.22.2 answered.
- `qopts=G` in type `Substructure` now returns Arthor's rows for a drawn
  stereocentre however the centre is written. The README said in 2.22.1 that
  ours could be smaller; it no longer is on the queries measured.
- The pair this README has used as its example of `G` moved with it:
  `C[C@H](N)Cc1ccccc1` on the 3 004-molecule collection is 218 without `G`
  (it was 207) and 108 with it (it was 101; its mirror 112, was 105) — 108 and
  112 are the rows Arthor returns. On 2 897 806 ChEMBL molecules: 148 343
  without `G` (was 141 836), 39 975 with it (was 36 902), the mirror 91 789
  (was 88 687).
- The sentences in the 2.2.0 and 2.3.0 notes below about a bracket count being
  a requirement in a SMILES query (`C[NH3+]` "does not find
  tetramethylammonium") describe those releases and no longer this one.

**What did not change, deliberately.**

- **A radical written as one keeps the count it wrote**: `[CH3]`, `C[CH2]`,
  `[SiH2]C`. Here the references disagree with each other — Arthor ignores the
  count (`C[CH2]`: 2 742), RDKit matches a radical to no ordinary atom (0) —
  and we answer as before (2 524).
- An atom the valence model cannot show to be closed-shell keeps its count
  too: a metal, an element below its usual valence, an anion of an element
  outside the organic subset (`[AlH3-]`).
- A hydrogen written as an atom — `[2H]C` — is still an atom of the query, and
  the hit must hold it.
- ⚠ `[H]C` still finds nothing here, where Arthor finds 2 883 and RDKit 2 992.
  That is an older, separate question about a plain hydrogen atom in a query,
  and it is open.
- Without `qopts=G` a drawn stereocentre still matches both hands, where
  Arthor's rows hold the one drawn. Also open.

## 2.22.2 — 2026-12-03

No answer to a query that was answering moved, and nothing needs rebuilding.

### A molecule the index holds can be asked as a query again

A `Substructure` query written as SMILES was refused with `400 Invalid SMILES`
— "cannot kekulize the aromatic system" — for a small family of molecules that
the index itself accepts, all rings we read as aromatic: with a nitrogen
radical (`C1=C[N]C=C1`, the pyrrolyl radical; indolyl, imidazolyl, tetrazolyl
— 26), with phosphorus (`[P]1[P][P][P][P]1`, `CC1=C[P]C=C1C` — 9), or an
`[nH+]`/`[n+]` cation with no radical (`C1=CC=C2C(=C1)C(=C[NH+]2)…` — 8).
**43 of the first ten million PubChem rows.** Asked of 2.22.1 against an index holding exactly those 43,
every one is refused; asked of 2.22.2, every one answers and finds itself.

The cause was a step added in 2.2.0, when hydrogen counts began to include
hydrogens written as atoms: to decide which atoms of the query that applies
to, the server writes the query out and reads it back, and for these molecules
our own writer produces a string our own reader refuses. That refusal was
passed on to you. Now such a query is matched as it was before 2.2.0 — every
atom keeps the hydrogen count it wrote — and is not refused. The refusal was
seen on 2.22.1; that it began with 2.2.0 is read from the change, not from
running the versions between.

**What such a query finds.** More than the radical: `C1=C[N]C=C1` asks for the
ring and nothing about the nitrogen's hydrogen or its unpaired electron, so on
a small test collection it finds pyrrole, N-methylpyrrole, indole and carbazole
beside itself — 23 rows where RDKit, reading the query as a molecule, finds 4.
That is how these queries answered before 2.2.0, and it is our standing
difference from RDKit on radicals, not something this release chose.

**What is still open.** The string our writer produces for these molecules is
still one our reader refuses; only search no longer depends on it. And if such
a query also writes a `[2H]` beside an atom with its own hydrogen count, that
hydrogen is not added to the count, as it would be for any other query.

## 2.22.1 — 2026-12-03

No search answer moved and nothing needs rebuilding. A fix to what a server
says about a count when you run it with `--max-candidates`, and a correction to
what this page's neighbour, the README, said about Arthor.

### A count that examined every molecule is no longer called a floor

Under `--max-candidates N` a search stops once it has examined N molecules, and
says so: `warning` reads "count truncated … recordsFiltered is a floor" and a
negated search (`qopts=N`) is refused, because the negation of a partial count
is wrong. The bound is checked between batches, so a search can run past it —
and on a small database it could run past it *all the way to the end* and
still be reported as cut short.

On a 3 004-molecule collection under `--max-candidates 100`, 2.22.0 answered
benzene with the full 1 973, the warning that this was a floor after
"verifying 3004 molecules", and a `400` for the negation. 2.22.1 answers 1 973
with no warning and the negation with 1 031. A formula search had the same
defect through the same check and is fixed with it.

A search that really was cut short is reported exactly as before: on the same
collection built as two shards, benzene answers 1 309 after 1 587 molecules,
with the warning, and its negation is refused.

**What this does not do.** It does not make the bound exact, and under it the
same search can come back complete on one run and cut short on the next: six
fresh servers on the one-shard collection gave the complete 1 973 four times
and 1 536 "after verifying 2048 molecules" twice, depending on how the worker
threads divided the batches. Each answer says truthfully which it is. If you
need a search to stop, the time bound is the one to rely on; this one bounds
work on a large collection and is approximate by construction.

### The README no longer says Arthor ignores a drawn stereocentre

It said that without `qopts=G` we match both enantiomers "which is what both
Arthor and RDKit do by default", with Arthor answering 212 for a chiral query
and 212 for its mirror. That was Arthor's *count* when fewer rows are requested
than there are hits. **The rows it returns are 108 and 112** — it tells the two
hands apart with no option set. Nothing in our behaviour changed: without `G`
we still match both. But if you are moving from Arthor and your queries draw
stereocentres, without `qopts=G` you get both hands where Arthor gave you one.
The README's section on `G` now says what was measured, including one case
where `G` returns fewer rows than Arthor does; both differences are open.

## 2.22.0 — 2026-12-03

No search answer moved and nothing needs rebuilding. ⚠ **One behaviour of
polling changed — read *What a slow poller sees* below if a client of yours
polls a running search less often than every five seconds.**

### A search nobody is polling stops

A substructure, SMARTS or formula search answers at once with what it has
found and goes on counting in the background while the client polls. Until
now nothing stopped that scan when the client went away: a closed tab, a
script that gave up, or — since 2.21.0 — our editor's live hit count, which
supersedes its own request every time the drawing changes. Each such search
ran on every core to its end or to `--max-seconds`.

**Measured on 2.21.0, on 8 476 763 molecules**: eight counts asked once each
and never polled — the drawing of benzene, atom by atom — kept the server at
up to 56 threads and about nine cores for four seconds after the last of them,
and an ordinary search run beside them took 3.75 s where alone it took 1.59 s.
All eight scans ran to the end for nobody.

**`--abandon-after-seconds N`** (`MOLECULO_ABANDON_AFTER_SECONDS`; default
**5**, `0` never) stops a search nobody has asked for in that long. Five
seconds is seven polls of our page, which asks every 0.7 s. The same
measurement on this version, with the option at 1 because a search on that
collection takes a few seconds, against the option off: the server peaked at
23 threads against 56, was idle two seconds after the last count against
four, and the search beside them took 2.27 s against 3.76 s (alone: 2.29 s
and 2.27 s). ⚠ The laptop was building an index beside both readings, so the
pair is comparable with itself and not with the 2.21.0 figures above.

**And at the default, on the whole of PubChem — 124 427 346 molecules, 16
shards**, this version's published binary, the same eight unpolled counts and
one polled search beside them (pyridine; alone it takes 25.9 s and 25.7 s
there, under the 30-second limit):

| | `--abandon-after-seconds 0` | default (5) |
|---|---|---|
| the search beside them | **stopped at the 30 s limit: 4 621 658 hits, a floor, after 37 316 696 molecules** | **complete: 20 030 913 hits in 27.9 s** |
| server threads | 81 to 111 for 25 s | 78 at the start, 23 — the one polled search — five seconds later |
| the three counts asked again afterwards | each a count cut at the 30 s limit, a floor | each started afresh: `hasMore: true` and a new floor |

What is stopped is discarded, not kept as an answer: **the next request for
that search starts it again, and is never shown the abandoned count** — not
as a total, not with a warning, and a negated search is not refused over it.

### What a slow poller sees

⚠ A client that polls a running search **less often than the interval**, on a
search that takes **longer than the interval**, finds it restarted:
`recordsFiltered` can be lower than on the poll before (still with
`hasMore: true` — a floor, as always), and a page read during the first run
may hold different rows from the same page later. On 2.21.0 that client's
search simply ran on. **Each restart is three times as patient as the one
before** — 5 s, 15 s, 45 s — so such a client converges after a restart or
two; a search re-asked and then left still stops. To avoid restarts, poll at
least every few seconds or raise the option; `0` restores the old behaviour
whole, old cost included.

A poll counts as asking from the moment its request arrives, even while it
waits for a free search slot. If it waits *longer than the interval* while its
search is still running, it finds the search restarted.

### What this does not do

- **A superseded count still runs for the interval.** Someone drawing on a
  collection where a search takes longer than five seconds still starts one
  scan per pause, each living about five seconds past its last poll; they can
  overlap. The server learns that a search is unwanted only from silence.
- `--no-search-limit` does not turn this off — it bounds no search anyone is
  polling. Pass `--abandon-after-seconds 0` for that.
- Similarity is one request with no polling and is unchanged.
- A coordinator's parts each apply the option themselves; give them the same
  value.
- The decision is made between blocks of molecules, like the deadline, so a
  search stops a moment after the interval, not on it.

## 2.21.0 — 2026-12-02

No search answer moved and nothing needs rebuilding: this release is the
search page alone. ⚠ **Operators of large collections: read *What it costs*
below** — the count starts searches on the server as someone draws.

### A live hit count beside the drawing

**While our own editor (`moleculo`, beta) is open, the line under the drawing
shows how many hits the drawing finds**, on its right. It is asked a moment
after the query the drawing writes last changed — about 0.4 s — and again when
the search type, the collections or the locks change. It is the page's own
search for what the drawing writes, with those settings, asking for no rows.
**Substructure and SMARTS are counted; Similarity and Formula are not** — a
similarity's count is the whole collection, and a formula search would read
the drawing's SMILES as a formula and answer 0 for every drawing.

It is never a bare number, and each state says which it is:

- ***N* so far · counting** — the search is still converging. A first answer
  is a floor, not a total: it is asked again every 0.7 s until the server says
  it has settled, as the results table already does.
- ***N* hits** — settled.
- **at least *N*** — the search stopped before every candidate was checked;
  the server's warning follows it and is in the tooltip.
- **0 hits** — with the server's explanation beside it when it gives one.
- **the server's reason**, in red and with no number — the server refused the
  query as written (its 400, with its own answer: the type turned back to
  Substructure over a drawing that writes SMARTS, say). Red is kept for this
  alone.
- **server busy (503)**, the server's message with its status (a 404 for a
  collection that has gone, say), or **no answer (*status*)** when the body is
  not the server's — a proxy in front of it — and **no answer** when the
  server could not be reached at all. No number, not in red: none of these
  says anything about the drawing. Not asked again until the query or a
  setting changes.
- **no collection selected.**
- **nothing** for an empty drawing, for an invalid one — a count beside a
  drawing that writes nothing would be the last drawing's — for Similarity
  and Formula, and while the query field says something other than the
  drawing: typed into by hand, the field is what Search would ask, so the
  drawing's count leaves at once, and comes back when the field is read into
  the editor (*read the field*) or the drawing is edited.

An answer for a drawing that has since changed is dropped, so a count never
belongs to anything but what is drawn. Moving an atom changes nothing the
count depends on, so the count stays and nothing is asked. The count is a
polite live region that does not take focus, and its space is reserved, so the
drawing does not move as it changes.

**What it costs.** The page limits what it *asks*: one request in flight, sent
once the query has rested for 0.4 s, and nothing while the editor is closed,
when another editor is shown, or after the query is submitted. ⚠ **The server
does not stop what it was asked.** A count is an ordinary search: the request
holds an admission slot only until its first answer, the scan then goes on in
the background on as many threads as the machine has, and nothing cancels it.
A superseded count's request is aborted in the browser, but **its scan keeps
running until it finishes or reaches the search deadline (`--max-seconds`;
with `--no-search-limit`, until it finishes)**. So on a collection where a
search takes seconds, drawing a structure atom by atom starts one scan per
pause, and those scans overlap. A count that settles is not wasted: when the
field holds what the drawing wrote, pressing Search asks the same query, text
for text, and the server hands back the search the count already ran, for as
long as it is among the 64 searches it remembers.

⚠ **Only our editor has it**; JSME, which still opens first, and Ketcher do
not. The editor asks for the count through a function the page hands it and
knows nothing of the server, so the editor packaged on its own later can keep
it. Checked end to end on world-drugs: benzene drawn in the editor reads
*1 973 hits*, as the search does.

## 2.20.0 — 2026-12-02

No search answer moved and nothing needs rebuilding. ⚠ **`index build
--shards` behaves differently when a shard fails and when it is run again** —
read the first three points below if a script drives it.

### Building a database of shards

**`index build --shards N` no longer touches the destination until the whole
database is built.** It built in place. Measured on 2.19.0: a new database
was a directory of shards with no `database.json` for the length of the
build, which a server starting or reloading skipped with a warning each
time; and a `--replace` rebuild swapped the live database's shards out one at
a time, so it served incomplete — each replaced shard named as unavailable —
until the last one sealed, and a rebuild that stopped half-way had already
destroyed the old shards. It now builds in `<name>.building` and publishes
with one rename once every shard has sealed; with `--replace` the old
database is whole and served until that moment.

- **A shard that fails publishes nothing.** The destination is untouched —
  including a complete database `--replace` would have swapped out — and the
  shards that sealed are kept in the staging; `--resume` builds only the rest.
  It used to publish the database without the failed shard, and its manifest
  listed only what sealed, so it opened as if complete.
- **A staging is never removed unasked.** One found without `--resume` is
  refused, naming it; `--resume` refuses one planned for another `--shards` or
  `--generation`, one with no build plan at all, and a single build's
  staging, which shares the name. For a staging with no plan that holds only
  shard directories, both refusals name the way on: move it back to
  `<name>` and `--resume`, which checks its shards before continuing it. A staging keeps its plan until it has been
  published, and every staging `--resume` continues is checked against the
  input — a complete one too — so a staging of another input is never
  published.
- **`--resume` with no staging still repairs a published database in place**,
  as before: missing shards built, the manifest rewritten.
- **A destination that is neither a database nor empty is refused, even with
  `--replace`, before anything is built.** So is one that is a file or a
  symbolic link.
- **A `--replace` stopped between its two renames is refused by the next
  build**, which describes each directory and gives the command to finish or
  undo it, and moves nothing. So is a leftover `<name>.old.building`.
- A relative destination such as `zinc20.idx` publishes; it used to fail after
  publishing.
- **A build destination whose name ends in `.building` is refused**, with or
  without `--shards`: it is the name every staging takes, and a server never
  shows a database by it.
- **`index append` and `index migrate` no longer remove or move a database,
  a shard or a sharded build kept under their own working names.** A
  database named `X.appending`, `X.old`, `X.migrating`, `X.migrated` or
  `X.v3` stages where an append or migrate of `X` works, and `X.appending`
  and `X.replaced` are also where an older binary left an append's work. They
  now refuse, naming the directory, and remove only what is none of these —
  or, at an append's staging name, its own leftover, proved by the shard it
  hard-linked. An append used to remove a complete database named
  `X.appending` and exit 0, and `migrate` could put a sharded build in
  `X`'s place.
- **`--replace` over a database of the same or a higher generation is
  refused before anything is built**, and leaves nothing behind. It used to
  build every shard, refuse each one at the end, leave `shard-NNNN.building`
  directories inside the live database and report that it "will serve
  degraded", which it did not: it was untouched.
- **The checks a rerun gets — another generation, another division of the
  input, a shard outside the asked range, a directory that is not a shard —
  are made in the directory the build works in**: the staging a `--resume`
  continues, or the published database it repairs in place.
- **A `--shards` build that 2.19.0 or earlier left unfinished — killed before
  it wrote `database.json`, so the directory holds only `shard-NNNN`
  directories — is continued by rerunning the same command with `--resume`.**
  Its sealed shards are checked where they stand against the input,
  `--shards` and `--generation` given; only then is the directory moved to
  `<name>.building`, only the missing shards are built, and the database is
  published when complete. If the check refuses, nothing is moved — rerun with
  the input and numbers the build was started with. Without `--resume` such a
  directory is refused, naming the flag; one that holds anything besides
  shard directories, or databases that only carry shard names, is refused as
  before and not moved.

## 2.19.0 — 2026-11-21

No search answer moved and nothing needs rebuilding.

### Added

- **What a SMARTS lost is marked on the drawing.** When a SMARTS read into
  the built-in editor asks something the editor cannot draw, the note under
  the canvas already said how many atoms and bonds it left out; now each of
  them is marked where it sits — a dashed ring round the atom, a band under
  the bond — until the drawing is changed.

### Still true

- ⚠ **Configuration in a SMARTS is not drawn**, and neither are atom maps:
  both are named as lost, and neither has a place on the drawing to mark.

## 2.18.0 — 2026-11-21

No search answer moved and nothing needs rebuilding.

### Added

- **A SMARTS is read into the built-in structure editor.** *Read the field*
  with the search type on SMARTS — or any text that is not a SMILES, such as
  `*c1ccccc1` — now draws the query: atoms and bonds in the editor's own
  vocabulary (any atom, one of a list, none of a list, hydrogen and
  connection counts, in a ring or not, aromatic or not; any bond, ring bond).
  Until now a SMARTS could be drawn and written but not opened again.
- **What the editor has no word for is counted and named, not dropped**:
  `$()`, `D`, `v`, `r`, `x`, `!@`, lists such as `-,=`, atom maps, and every
  `@`, `/` and `\` — configuration is not read from a SMARTS yet. The drawing
  is still made, and the note under the editor says what it leaves out.
- **Checked, not assumed.** After translating, the editor writes the drawing
  as it would for a search, reads that text back, and compares it with the
  SMARTS atom by atom and bond by bond; only what compares equal is counted
  as kept. Of the 162 queries this project is tested on (56 of its own, 94
  PAINS patterns, 12 about hydrogens), 98 are read with nothing lost, 63 name
  a loss and 1 is refused as no drawable structure. For all 98, the SMARTS
  and what the editor writes back find the same molecules — by this engine
  and by RDKit — on three collections of 22 423 molecules and on 57 956
  ChEMBL molecules, where 72 of them have hits.
- **A bond that is single or aromatic.** In a SMARTS a bond with no symbol
  is either; the editor writes a drawn single bond beside a query atom as
  `-`, so `[#6][#7]` read in would have come back as `[#6]-[#7]`. Such a bond
  is kept as what it was, written `-,:`, drawn with a dotted line beside it,
  and is one more step of the query tool on a single bond.

### Still true

- ⚠ **Configuration in a SMARTS is not drawn.** `C[C@H](N)O` and `C/C=C/C`
  are read without their marks, and *stereo marks* is named.
- ⚠ **The comparison is cautious.** A question spelled in a way its rules do
  not reach is reported as lost though it may be the same; it never reports
  a different question as kept.
- ⚠ A SMARTS whose atoms cannot be a structure — a nitrogen with four bonds
  and no charge said — is refused with the reason.
- Everything 2.17.0 listed.

## 2.17.0 — 2026-11-19

No search answer moved and nothing needs rebuilding.

### Changed

- **The built-in structure editor holds a drawing of 160 atoms**; it held 80.
  Of 144 890 ChEMBL molecules, 1.51% have more than 80 atoms and 0.41% more
  than 160. The old limit rested on one shape timed on a heavily loaded
  machine. Measured again: at 160 atoms an edit costs 1 to 3 ms for chains,
  rings and peptides, 12 to 14 ms for fused sheets, and 54 ms for the worst
  shape that is answered at all. The slowest edit there is — a refusal after
  about 0.3 s, of a shape no molecule has — is the same at 80 atoms as at
  160. All 1 587 sampled ChEMBL molecules of 81 to 160 atoms were read into
  the editor and written back: RDKit calls 1 586 the same molecule, and the
  editor names what it lost on the other.

### Fixed

- **A double bond drawn the other way round is said.** Reading a SMILES into
  the editor lays the molecule out, and on a large ring the layout can draw
  a trans bond cis. The editor checked that a geometry could be read from
  the layout, not that it was the same one: one 34-membered polyene came
  back with two bonds turned and nothing said. It is named as lost now.

### Still true

- ⚠ **The layout of a large flexible molecule is crowded.** A peptide of a
  hundred atoms read from SMILES is drawn with bonds crossing. What is
  written back is right; the picture is hard to read.
- ⚠ An atom map is not drawn, and the editor says so.
- Everything 2.16.0 listed.

## 2.16.0 — 2026-11-19

No search answer moved and nothing needs rebuilding.

### Added

- **The built-in structure editor draws mass numbers and exact hydrogen
  counts.** The panel the query tool opens on an atom has two more fields,
  about what the atom *is*: a mass number, and a hydrogen count that stands
  whatever the bonds say. `[13CH4]`, `[2H]O[2H]`, a radical `C[CH2]`, a
  carbene `C[CH]C` are read into the editor with nothing lost — they used to
  be drawn as the plain molecule, with *isotopes* or *hydrogen counts* named
  as left out — and written back as the same molecule. Only an atom that
  needs its count said carries one; every other atom's hydrogens are still
  the valence model's. Both travel with a copy and survive clean-up.
  On an atom that also carries a question, they are part of the question:
  `[#6,#7;13*;H2]`. Isotope questions were run through RDKit over 7 080
  ChEMBL molecules, 3 084 of them holding an isotope — the three collections
  the other rows use hold none: RDKit finds what we find for each written
  SMARTS, and what it finds for the same question written by hand.

### Fixed

- **A stereocentre with four drawn neighbours is read from a drawing.** In
  the built-in editor a wedge on a centre without a hydrogen — a quaternary
  carbon, a centre whose hydrogen is drawn — was refused as stating nothing,
  and a SMILES read into the editor came back without that centre and
  **without a word**. The lift a wedge gives its atom was a fixed length
  sized for a molfile's bond, and on a page, where a bond is many times
  longer, it was too small to read. It is proportional to the bond now. Of
  4 734 ChEMBL molecules with stereochemistry read into the editor and
  written back, RDKit calls 4 720 the same molecule and the editor names what
  it lost on the other 14; before, 592 of 3 909 came back as a different
  molecule with nothing said. This has been so since the editor first drew a
  wedge.
- **A wedge is drawn on a single bond.** A phosphine oxide's phosphorus or a
  sulfoximine's sulfur could be given its mark on the `=O`, which the editor
  cannot draw; the centre was lost, silently. Single bonds are tried first.
  ⚠ This also moves which bond carries the wedge in some **molfile and SD
  output**: 36 lines differ over 30 000 ChEMBL molecules, and RDKit reads the
  same configuration from both — 10 576 of 10 579 before and after.
- **What a drawing cannot state is said.** A centre whose wedge does not read
  back, a double bond a drawing takes no geometry from (a ring oxime between
  two stereocentres), a mass number outside 1–999: each is named when the
  SMILES is read in, where a wedge merely *existing* used to count as kept.

### Still true

- ⚠ **An atom map is not drawn.** `[CH3:1]` is read as the atom without its
  map, and the editor says so.
- ⚠ A hydrogen count the drawing says is one the search holds a row to, as
  it does a count written in a SMILES: `C[NH2]` does not find a
  dimethylamine.
- Everything 2.15.0 listed.

## 2.15.0 — 2026-11-19

No search answer moved and nothing needs rebuilding.

### Added

- **Clean-up in the built-in structure editor.** One button lays the drawing
  out again with the engine's own layout — the one a SMILES read into the
  editor is drawn with — and redraws the wedges and the crossed bonds that
  layout needs. Questions on atoms and bonds stay where they were. It is one
  edit, undone by one undo.
- **A chain tool.** Drag, and a zigzag chain is drawn as long as the drag,
  from the atom the drag began on or from a new one; a click grows by one.
- **Rings of seven and eight** beside the three to six.

### Still true

- ⚠ **Clean-up is applied only if the drawing then states what it stated.**
  The drawing is described before and after; if the two differ — a centre
  the new layout has no wedge for, a double bond it draws with both
  neighbours on one side — nothing is changed and the editor says so.
- ⚠ A chain is not joined to atoms it is drawn across.
- ⚠ Looked at in Chrome, by eye and by test. Safari, Firefox and touch are
  unchecked.
- Everything 2.14.0 listed.

## 2.14.0 — 2026-11-19

No search answer moved and nothing needs rebuilding.

### Added

- **In the built-in structure editor, a carried fragment joins what it is
  dropped on.** Select atoms, drag them, and let go with one of them on an
  atom that was not moving: it is folded into that atom, which keeps its
  place, its element, its charge and its question. While the fragment is
  carried, the atoms it would join are marked. A ring dropped atom on atom
  over a ring is one ring.
- **Copy and paste go through the system clipboard.** A copy puts the
  selection there twice: as the SMILES — or SMARTS — the engine writes for
  it, which pastes into anything, and as the fragment itself, which pastes
  into another editor on another page with its coordinates, wedges and
  questions. A paste takes a fragment if the clipboard holds one and a SMILES
  otherwise, so a structure copied from a paper, a spreadsheet or a search
  result pastes in as a drawing.

### Still true

- ⚠ **A paste joins nothing by itself.** What was pasted lands under the
  pointer, selected; carry it onto the atoms it should join.
- ⚠ **Text that is not a SMILES is refused**, with the reason under the
  editor, and nothing is pasted in its place. A SMARTS is such a text:
  reading one into the editor is not done.
- ⚠ A fragment from the clipboard is checked before it is used — elements the
  engine knows, finite coordinates, bonds between its own atoms — and
  refused whole if any of it is wrong.
- ⚠ Looked at in Chrome, by eye and by test. Safari, Firefox and touch are
  unchecked.
- Everything 2.13.0 listed.

## 2.13.0 — 2026-11-19

No search answer moved and nothing needs rebuilding.

### Added

- **The built-in structure editor draws query features, and writes them as
  SMARTS.** A new tool, *query*. Click an atom and a panel asks what it may
  be: as drawn, any atom, one of a list of elements, none of a list; with a
  hydrogen count, a connection count, in a ring or in none, aromatic or
  aliphatic. Click a bond and it becomes *any bond*, a second time *a ring
  bond* of the order drawn, a third time plain. A drawing with a feature is
  written as SMARTS into the query field and the search type moves to SMARTS;
  one without is a SMILES as before. Atoms drawn plain keep their wedges and
  their cis and trans.
  How it is written: the engine's SMILES writer walks the drawing as it
  always did — order, ring numbers, each stereocentre turned for the order
  its neighbours come out in — and each feature's text stands where its atom
  or bond would have. Nothing compiles a pattern back into text.
  Measured against RDKit 2026.03.5 on 29 rows covering every feature, over
  world-drugs, mcule and real-space (22 423 molecules): for each written
  SMARTS RDKit finds the molecules we find, and — with configuration
  enforced — the molecules it finds for the same question written by hand in
  other primitives; six control rows whose hand-written SMARTS asks something
  else come out different wherever the collection holds anything to differ
  on.

### Fixed

- The note under the editor still said *no stereo or query features yet*;
  2.8.0 had made the first half of that false.

### Still true

- ⚠ **An atom with a query feature states no configuration**; a wedge on it
  is refused under the editor. A bond drawn as a question carries no `/` or
  `\`, so a double bond that needed it for its cis or trans is written
  without one — said under the editor, never the other isomer.
- ⚠ **A query atom is perceived as the element it was drawn as.** That is
  what keeps a ring aromatic with *any atom* in it; it also means a drawing
  that is not a valid molecule for the drawn element is refused even where
  the question would allow another.
- ⚠ **One shape where RDKit can read the SMARTS as the mirror image**: a
  ring sulfoxide or sulfilimine whose S=O or S=N bond is drawn as *any bond*,
  searched with configuration enforced (`G`). In a sweep of 13 598 drawings
  with one feature each, 33 — all of that shape — matched the drawn
  enantiomer here and the other in RDKit; not every such drawing does. It is
  the divergence 2.3.0 documented for `[S@@+]1=,-[O-]`, reached now from a
  drawing.
- ⚠ **A SMARTS typed or pasted into the field is not drawn**: reading one
  into the editor is not done.
- ⚠ Looked at in Chrome, by eye and by test. Safari, Firefox and touch are
  unchecked.
- Everything 2.12.0 listed.

## 2.12.0 — 2026-11-19

No search answer moved and nothing needs rebuilding.

### Added

- **The built-in structure editor works on several atoms at once.** A new
  tool, *select*: drag a box, or click atoms and bonds one by one — shift adds
  to what is selected and takes away from it. A drag that starts on the
  selection moves all of it; Delete removes it; Ctrl+C, Ctrl+X and Ctrl+V
  copy, cut and paste it, wedges and crossed bonds included, under the
  pointer; Ctrl+A selects everything and Escape lets go. A copy made in one
  editor on a page pastes into another. Selecting is not an edit: it changes
  no SMILES and adds nothing to undo.

### Still true

- ⚠ **A fragment moved or pasted onto atoms already drawn is not joined to
  them** — two atoms sit on one another until one is moved. Dragging a single
  atom with the move tool still merges, as before.
- ⚠ The copy is the editor's own: it does not reach the system clipboard, so
  it does not paste into another page or another program.
- ⚠ Checked in headless Chrome only, with a mouse; touch and other browsers
  are as unchecked as they were.
- Everything 2.11.1 listed.

## 2.11.1 — 2026-11-18

No answer moved and nothing needs rebuilding.

### Fixed

- **A SMILES query with a hundred rings or more is a query.** A structure
  search writes your SMILES out and reads it back as a pattern, and the two
  did not agree on how a ring bond past the 99th is numbered: the writer said
  `%(100)`, the pattern reader took only `%nn`, and a valid query — 120
  cyclohexyl rings in a chain — came back `400`, *input ended unexpectedly*.
  The pattern reader now takes `%(n)`, in a SMARTS you write as well; RDKit
  reads it there too.

### Still true

- ⚠ **A SMILES we write still numbers every ring bond anew**, so a molecule
  of a hundred rings is written with `%(100)` where another writer would
  reuse `1`. We read that form, and so does RDKit; a strict OpenSMILES reader
  does not. It shows in `identity`'s `parent` and in the tautomer report.
- ⚠ A SMILES query is still held to 512 aromatic atoms and 4 096 atoms, so
  eighty-six benzene rings in one query are refused by that limit, by name.
- Everything 2.11.0 listed.

## 2.11.0 — 2026-11-18

Nothing needs rebuilding: identity keys are computed when you ask, not stored.
⚠ **An `identity` answer can move, for a SMILES that carries a chiral mark on
an atom that is no stereocentre** — in ChEMBL as published there is no such
row.

### Answers moved

- **A chiral mark on an atom that is certainly no stereocentre no longer
  makes another compound.** `C[P@@]1c2ccccc2-c2ccccc21` — a phosphole whose
  phosphorus sits between two identical arms — keyed apart from the same
  molecule written without the mark, and from its own `@` spelling, so
  `identity` answered *not held* for a compound you held. The mark is now left
  out of the identity key and of the canonical SMILES, and the built-in
  editor refuses a wedge drawn on such an atom, saying why.
  ⚠ **The rule is narrower than RDKit's, on purpose.** *Two substituents the
  graph cannot tell apart* is not enough to call a mark redundant: the ring
  carbons of a cis-1,4-disubstituted cyclohexane are exactly that, and their
  marks state cis — 77 436 marked atoms in 40 736 ChEMBL molecules. A mark is
  dropped only where nothing else could tell the two apart: two or more
  hydrogens on the atom; two like branches hanging off it that carry no
  stereo mark of their own (two methyls, the oxygens of a sulfone); or a ring
  atom with exactly two like neighbours, in a fragment that holds no other
  stereo mark at all. ⚠ *Exactly two*, because a spiro atom between two like
  rings has two like pairs and is a real centre — (R)- and (S)-SPINOL differ
  there and nowhere else. RDKit 2026.03.5 drops that mark; we keep it.
  Measured against RDKit's reading, on SMILES with unvetted marks spliced in
  (ChEMBL as published cannot show this — RDKit wrote it and dropped them):
  one stray mark per molecule, 20 000 molecules, 25 of them unread by RDKit
  → 9 717 of the 9 802 marks RDKit drops, and none of the 10 173 it keeps; a
  mark on every atom that could carry one, 20 000 molecules → 14 846 of the
  17 786 RDKit drops, and **none of the 31 600 it keeps**. The string as
  written keys as RDKit's reading of it on 17 626 of those 20 000, where it
  was 7 153. Over ChEMBL as published, 3 187 207 marked atoms: none dropped, and
  all 2 897 800 identity keys are unchanged.

### Still true

- ⚠ **A ring atom with two like ring neighbours keeps its mark whenever the
  fragment holds any other stereo mark**, redundant or not, and a ring atom
  with more than one like pair keeps it always: the 2 940 of 17 786 above.
  Such a SMILES still keys apart from the one without the mark.
- ⚠ **Only identity and the canonical SMILES leave the mark out.** A SMILES
  is still read with it, `fmt=sdf` still draws a wedge for it, and a search
  under `G` still holds a target to it.
- Everything 2.10.0 listed.

## 2.10.0 — 2026-11-18

No search answer moved, no identity key moved, and nothing needs rebuilding.

### Added

- **The built-in structure editor reads cis and trans from the drawing.** A
  double bond states its geometry by where its neighbours are drawn, and the
  SMILES in the query field now carries the `/` and `\` for it; a SMILES with
  marks read into the editor is drawn as that isomer and writes back as it,
  where 2.8.0 named the marks as left out. ⚠ **A plain double bond in a
  drawing is therefore always one isomer or the other.** A new tool, *either*,
  marks a double bond as stating neither — it is drawn crossed, as a molfile's
  bond stereo 3 is — and a SMILES that leaves a geometry unstated arrives with
  that bond already crossed, so `CC=CC` in is `CC=CC` out. A search ignores a
  query's double-bond geometry unless `G` asks for it, so nothing you searched
  for by drawing finds anything different.
  Only a bond with a cis and a trans to tell apart is read — RDKit's rule,
  the one `fmt=sdf` already crosses bonds by: not in a ring of seven atoms or
  fewer, and each end with two substituents the graph can tell apart.
  Measured against RDKit reading its own drawings: 20 000 ChEMBL molecules
  with a marked double bond → 19 948 the same molecule, 52 with something left
  unstated, **none wrong**; our own layout of the same selection → 19 882 /
  118 / 0; 343 world-drugs molecules → 343 either way. Through the editor's
  own model, in page coordinates: 3 185 of 3 185.
- **`write_canonical` — the SMILES the editor shows as canonical, and the
  form strings of the tautomer report — is one string per molecule where a
  double bond is marked.** It wrote the marks as they were stored, and which
  slash is written, and on which neighbour, is notation: `C/C=C/Cl` and
  `C\C=C\Cl` came out as two strings. Two random spellings of 20 000 ChEMBL
  molecules with a marked double bond gave two different strings on 10 071;
  now on none. ⚠ The identity key never had this defect — it is built on cis
  and trans — and it did not move on those 20 000; RDKit reads each of the
  20 000 new strings as the molecule it was written from. What changes is
  which slashes a form in the tautomer report is printed with, not which form
  it is. ⚠ Marks that contradict each other at one atom (`F/C(\Cl)=C/F`) are
  written as they were stored, not tidied into an isomer.

### Still true

- ⚠ **A drawing that does not say is written as not saying.** A neighbour
  drawn in line with the double bond (within 2.9°, where RDKit stops reading
  too), or both neighbours of one end on the same side, gives no geometry and
  a line under the editor. RDKit takes one neighbour's word in the second
  case; we refuse it.
- ⚠ **An *either* bond between two drawn ones, on a chain with nothing else
  to carry a mark, cannot be written at all** — no SMILES says *trans,
  unstated, trans* along `C=C–C=C–C=C` — and then all three are left unstated
  and the editor says so, rather than the middle one stated by accident.
- ⚠ A double bond whose two ends differ only in the stereochemistry further
  along — one exocyclic to a bridged ring — is not read: 11 of the 20 000.
- ⚠ Our own layout draws some macrocycle double bonds with both neighbours on
  one side: 101 of 20 000 ChEMBL molecules read into the editor lose a
  geometry that way, and the editor names it when it happens.
- Everything 2.9.0 listed.

## 2.9.0 — 2026-11-18

Nothing needs rebuilding. ⚠ **An answer can move, for a query that holds
`$()` on a row its recursive search could not finish** — on what we measured,
none did.

### Answers moved

- **A search that runs out of steps inside `$()` makes the row `undecided`; it
  used to answer *no*.** A recursive pattern was searched on a step budget of
  its own, 100 000 steps, whatever the search around it had. One that ran out
  was read as *does not match*: the row left the answer and was counted
  nowhere, under `!$()` it **entered** the answer, and a caller with no budget
  at all got the same. From 2.9.0 a row has one count of steps, spent by the
  search and by every `$()` it asks at every level, and a row that runs out —
  wherever — is `undecided`, counted and named as such. Nested `$()` no longer
  multiplies the work a row may cost.
  Measured with both builds: 31 queries holding `$()` (5 of our corpus's, 12
  PAINS patterns, 6 of RDKit's tautomer transforms, 8 written to nest two
  levels) over 499 973 PubChem and 300 000 ChEMBL molecules — every hit set
  identical, no row undecided; and the identity key of all 2 897 800 ChEMBL
  molecules is unchanged, so no index is stale. ⚠ That is a statement about
  those populations. The row that does move is written for the purpose: a
  path through a ten-atom clique, which 2.8.0 reports as absent — and as
  present under `!` — and 2.9.0 finds, or calls undecided on a smaller budget.

### Still true

Everything 2.8.0 listed. `$()` still nests two levels and no more.

## 2.8.0 — 2026-11-18

No search answer moved and nothing needs rebuilding beyond what 2.7.0 asks.

### Added

- **The built-in structure editor draws stereocentres.** Two tools, wedge and
  hash: click a single bond near its stereocentre and the SMILES in the query
  field states the centre; a chiral SMILES read into the editor is drawn with
  its wedges instead of being drawn without them. Wedges are read by the
  engine, the way a molfile reader reads them. Checked against RDKit
  2026.03.5 reading its own drawings: of 20 000 ChEMBL molecules, 19 894 read
  as the same molecule, 106 with one centre left unstated and none wrongly;
  through the editor's own model, in page coordinates, 1 817 of 1 817
  world-drugs drawings. ⚠ A wedge that cannot state a centre is named under
  the editor and left out of the SMILES. ⚠ Double-bond geometry is still not
  read from a drawing, and a SMILES read in with `/` or `\` says so. Remember
  that a drawn stereocentre constrains a search only under `qopts=G`.

## 2.7.1 — 2026-11-18

No answer moved and nothing needs rebuilding beyond what 2.7.0 asks.

### Fixed

- **An `index append` and a sharded `index build` running on one database no
  longer drop each other's shards.** Whichever finished last rewrote
  `database.json` from what it had read when it started; the other's shard
  stayed on disk and left the database, with no message. Each now lists into
  the file as it stands when it finishes. ⚠ This narrows the window from the
  length of a build to an instant and is not a lock: run `index inspect` on
  the database after running both. A build started over a database that
  already holds an appended shard is still refused, and the refusal now names
  `index append` as a cause.

## 2.7.0 — 2026-11-18

⚠ **Every index 2.0.0–2.6.0 built is now named stale, and one command
rebuilds it: `moleculo index migrate <database>`.** It needs no input file and
keeps every row identifier, record and deletion. Until you run it, the index
is served exactly as before — the server logs one warning per shard at open
and `/dt/data` carries a `perception` field on its entries. The format is 4 as
before. ⚠ **An answer moved for one way of writing a molecule and for nothing
else we hold**: no molecule of `ChEMBL` (2.9 million) or of the three
committed corpora reads differently.

### Answers moved

- **A ring bond written with an explicit `-` between two aromatic atoms is
  perceived like any other bond.** Since 0.x such a bond was never marked
  aromatic, on the ground that the author had called it single. That made
  aromaticity depend on the spelling: `o1c2ccccc2-c2ccccc21` and
  `c1ccc2c(c1)oc1ccccc12` are one dibenzofuran, and they had two `/identity`
  keys and answered a query for the aromatic bond differently. They are now
  one molecule, as RDKit 2026.03.5 reads them: 15 of 15 hand-written probes
  agree with it where 5 did not. A string in which the bond really is single
  — biphenyl's link, fluorene's five-ring, the riboflavin core — reads as
  before, because the ring model says so and no longer the dash. ⚠ 2.3.0
  listed this as *one enantiomer of some dibenzo-fused systems can have two
  identity keys*; it was never about stereochemistry. ⚠ PubChem writes no
  aromatic bonds at all and cannot hold the case.

### What to do

Run `moleculo index migrate <database>` once per database, at a time of your
choosing; see *Upgrading* in the README for time, disk and what a stopped run
leaves. A query is read by the new rules at once, so until a stale shard is
rebuilt a query written with such a `-` and a row written with one can
disagree — on a collection that holds such rows. A database served through
other servers is migrated on each part's machine.

### Still true

Everything 2.6.0 listed. One row found on the way is open: a chiral mark on
an atom that is not a stereocentre stays in the `/identity` key, so
`C[P@@]1c2ccccc2-c2ccccc21` and the same molecule without the mark have two.

## 2.6.0 — 2026-11-18

No answer moved. The index format is 4 as before; nothing needs rebuilding.

### Added

- **`index migrate` rebuilds a 2.x shard built before a chemistry change.** A
  2.x shard stores the chemistry it perceived at build, so after an upgrade
  that changes those rules it is served as built and named in `/dt/data`.
  Until now the only way to take the new rules was to build again from the
  input. `moleculo index migrate <database>` now rebuilds each such shard from
  the records it already holds, with everything a 1.x conversion promises:
  every row keeps its identifier, its record and its deletion, the generation
  does not move, each shard is swapped in whole, and a stopped run is finished
  by the next. A row the new rules can no longer store is deleted and listed
  in `<database>.migrate-refused.tsv`. A shard that is already current prints
  `already format 4 and current`. ⚠ No release has changed those rules yet, so
  no index is stale today; the next one that does will say so first.

## 2.5.0 — 2026-11-18

⚠ **An answer moved, only under enforced stereochemistry (`qopts=G`) and only
for a SMARTS that draws a stereocentre inside `$()`.** The index format is 4
as before; nothing needs rebuilding. Every other search answers exactly as
2.4.0 did.

### Answers moved

- **Under `G`, a stereocentre written inside `$()` is enforced.** Before, only
  the outer pattern was, so `[$(C[S@@+]1CCCC1(C)C)]` found both enantiomers.
  Now `[$(Q)]` finds what `Q` finds, at either depth of `$()` and under `!`,
  `,` and `;`. Over 1 898 chiral queries wrapped that way and asked of their
  own molecule and its mirror image (`tools/oracle/recursive-rows.py`), all
  1 336 that find the molecule bare found both enantiomers wrapped; now every
  one answers as it does bare. ⚠ This is not RDKit's answer everywhere. RDKit
  2026.03.5 enforces inside `$()` too, but on 564 of those 1 898 it answers
  differently wrapped than bare — 168 find the mirror image and 396 find
  nothing. This engine answers the same both ways.

### Still true

Everything 2.4.0 listed. An aromatic ring written with alternating bonds and
read as SMARTS still finds neither enantiomer under `G`, wrapped or not.

## 2.4.0 — 2026-11-18

⚠ **An answer moved, for one rare kind of stereocentre and nothing else.**
The index format is 4 as before; nothing needs rebuilding. A search over a
collection that holds no chiral secondary phosphine or arsine answers exactly
as 2.3.0 did — and `ChEMBL` and the first ten million compounds of `PubChem`
hold none.

### Answers moved

- **A chiral atom with one hydrogen and two bonds — a secondary phosphine or
  arsine, `C[P@H]CC` — is read as RDKit reads it.** When the atom was reached
  from a neighbour rather than opening the string, 2.3.0 and earlier read it
  as the mirror image, so two spellings of one compound had different
  `/identity` keys and, under enforced stereochemistry (`qopts=G`), some
  spellings found the other enantiomer. Over 201 spellings of 14 molecules
  written from every atom (`tools/oracle/hydrogen-centre-spellings.py`), 58 of
  the 72 such centres were mirrored against RDKit 2026.03.5 and none is now;
  the 129 centres of other kinds did not move. ⚠ As in RDKit, the same centre
  written with its hydrogen as an atom follows the ordinary rule, so
  `C[P@]([H])CC` and `C[P@H]CC` are opposite enantiomers. ⚠ As a SMARTS under
  `G`, RDKit does not enforce such a centre at all and matches both
  enantiomers; this engine enforces it.

### Still true

Everything 2.3.0 listed under *Known limitations* that this entry does not
name. Chirality inside `$()` is still not enforced under `G`.

## 2.3.0 — 2026-11-16

⚠ **Answers moved in this release, all of them on `/identity` or under
enforced stereochemistry (`qopts=G`), and one sentence of 2.2.0's notes is
withdrawn.** `/identity` now sees through hydrogens written as atoms and
through an alkali or alkaline-earth salt written with a bond; a ring
sulfoxide no longer matches its mirror image under `G`. 2.2.0 said a ring
sulfoxide query written as SMILES was not affected by that defect — it was.
The index format is 4 as before and an index 2.0.0–2.2.0 built is served
unchanged; nothing needs rebuilding. An ordinary search without `qopts=G`
answers exactly as 2.2.0 did.

### Answers moved

- **Under enforced stereochemistry (`qopts=G`), a ring
  sulfoxide no longer matches its mirror image, in SMARTS or in a SMILES
  query.** A chiral atom with three bonds and one ring-closure digit is
  mirrored only when the bonds it is matched through are all single, as when
  the same string is read as a molecule. Before, the SMARTS reader mirrored it
  whatever the bonds were. ⚠ **2.2.0's note that "the same query written as
  SMILES is not affected" was wrong.** A SMILES query is written out and read
  back as SMARTS, and for some atom orders a ring `S=O` or `S=N` query matched
  the mirror image of its own molecule. Over 233 `ChEMBL` ring sulfoxides
  written as `S=O`, 2 942 spellings as SMILES queries, 892 failed to find
  themselves before (375 found the mirror) and none fail now
  (`tools/oracle/stereo-self.py --sulfoxides`). Over 52 127 spellings of
  chiral world-drugs, real-space and `ChEMBL` molecules, every query that
  found its molecule before still does. Over 1 169 832 rows of one-centre
  molecules written every way (`tools/oracle/stereo-centres.py --seed 13
  --spellings 40`), every query now answers as the molecule's own spelling
  does: 78 702 moved to that answer and none away from it. ⚠ This departs from
  RDKit on purpose. RDKit decides from the first symbol written on the
  centre's bonds, so `(=O)` and `(~O)`, or `-` and `=,-`, find opposite
  enantiomers of one molecule there. We decide from the bond matched. 50 037
  queries of that population now differ from RDKit, all of them a widened
  bond.
- **`/identity` reads a hydrogen written as an atom as RDKit
  does.** A compound written with its hydrogens as atoms, as sketchers and
  molfile exports write it — `[H][C@@](C)(N)C(=O)O`, `OC([H])([H])C`,
  `[H][N+](C)(C)C.[Cl-]` — now has the identity of its plain spelling, in the
  query and in a stored row; before, it shared an identity with nothing and
  `/identity` answered "not held", `complete: true`. The hydrogens RDKit
  removes on reading are folded into their neighbour's count before the charge
  parent is taken; stereocentres keep their configuration, and a double bond
  whose configuration a hydrogen carried keeps it, conjugated systems
  included. Labelled hydrogens (`[2H]`, `[3H]`, `[1H]`), `[H+]`, `[H-]` and
  `[H][H]` stay atoms. Measured on RDKit's own re-spellings with every
  hydrogen an atom (`tools/oracle/explicit-hydrogen-spellings.py`): 67 586 of
  67 587 on the committed corpora and all 40 000 on a 20 000-molecule ChEMBL
  sample key as the plain spelling, against 57 and 8 before; the one left, a
  deuterium-labelled amidinium, keys two ways in its plain spellings too.
  Over 33 785 such spellings of 4 500 ChEMBL molecules with configured double
  bonds, half of them conjugated systems, no double bond of 64 309 changes
  its configuration through the fold (`tools/oracle/double-bond-stereo.py`,
  seeds 4040 and 4041; 6 are lost on one molecule, by a normalisation rule
  that loses them in the plain spelling and in RDKit too) — where RDKit's own
  hydrogen removal gets 66 wrong. ⚠ That is a deliberate difference from
  RDKit: `C/C=C(/[H])C(/[H])=C/C` is (Z,E) as written, and RDKit's default
  reading returns (E,E). Not universal: a spelling whose marks contradict
  themselves reads as its lowest mark does. Molecules without such a hydrogen
  key exactly as before. Matching is unchanged: a hydrogen atom is still an
  atom to Substructure and SMARTS.
- **`/identity` takes apart a salt of an alkali or
  alkaline-earth metal written with a bond.** `CC(=O)O[Na]`, `O=C1O[Mg]Oc2ccccc12`
  or `CO[K]` had a parent that kept the metal and shared an identity with
  nothing; a bond from Li, Na, K, Rb, Cs, Fr, Be, Mg, Ca, Sr, Ba or Ra to N, O
  or F is now broken before the parent is chosen, with the charges RDKit
  assigns, so such a row has the identity of the same salt written ionically
  and of its acid — checked on every covalent/ionic pair of a hand-written
  population of 80 molecules (`corpus/labelled-metals.smi`, 9 pairs). Where
  RDKit itself keys the two spellings apart — sodium azide and a diazotate
  written with a bond, whose RDKit parents are hydrazoic acid and the
  protonated diazotate — the covalent spelling keys as the ionic one here. Bonds
  from those metals to carbon, sulfur, chlorine, bromine or iodine (Grignard
  reagents, organolithiums, `Cl[Ca]Cl`) and every other metal — zinc, copper,
  platinum, tin, aluminium complexes — stay whole, which is deliberate and
  differs from RDKit, whose parent of cisplatin is ammonia. In practice an
  oxide, fluoride or hydroxide of these metals written with bonds now keys as
  its ionic spelling always did: magnesium oxide as the bare `[Mg+2]`, the
  same key as `[Mg+2].[F-].[F-]` and `[Mg+2].[OH-].[OH-]`, and lithium or
  beryllium hydroxide as water, because between ions of one heavy atom each
  the largest-fragment rule picks the heavier. On ChEMBL this moves 4 identity keys of
  2 897 819 molecules (magnesium oxide, magnesium salicylate twice, a calcium
  salt), each to the key of RDKit's parent; the committed corpora hold no such
  bond and did not move. Search, the index and the stored records are
  unchanged.
- **The tautomer count of a query written with hydrogen
  atoms.** An empty answer's `tautomerForms` counted a query spelled with its
  hydrogens as atoms as though those hydrogens could not move, and
  under-reported: 2 046 of 3 110 such spellings of the committed world-drugs
  and labelled molecules reported fewer forms than the plain spelling. They
  are now folded first. The count still depends on the spelling, as it did
  for plain spellings before: two plain spellings of the same 3 110 molecules
  report different form sets for 286. Queries without hydrogen atoms report
  exactly as before.
- **Normalisation rules 12 and 15 fire in every spelling.**
  Whether a rule that puts a double bond on a ring atom applied depended on
  which Kekulé structure the input's spelling gave, so `[O-]c1cccc[n+]1C` and
  `O=c1ccccn1C` had different identities while `C[n+]1c([O-])cccc1` and
  `O=c1ccccn1C` shared one. The ring is now re-solved after every rule, as
  RDKit does; rule by rule against RDKit, no rule disagrees on any molecule of
  the committed corpora, two 30 000-molecule ChEMBL samples or ten spellings
  each of every molecule a rule touches in them (`tools/oracle/normalize-rules.py`).
  34 identity keys moved on those populations, each to the key of RDKit's
  normalised form.

### Fixed

- **The SMILES writer no longer writes a chiral atom with aromatic bonds as
  its mirror image.** A phosphole's, thiophenium's or selenophenium's chiral
  centre carrying one ring digit was written mirrored: `CC1=CC=C[P@@]1C`
  came out as `c(c1C)cc[p@@]1C`, which is the other enantiomer to us and to
  RDKit. This reached the hit highlight, the identity endpoint's displayed
  parent, the tautomer report's strings, and a SMILES query, which is written
  before it is matched. Over 264 spellings of 17 such molecules
  (`tools/oracle/stereo-self.py --aromatic`), 72 written strings and 2
  canonical ones were the mirror image before and none are now. As SMILES
  queries under `G`, 262 of 264 find themselves, against 260 before. The 2
  that do not are a separate defect, an opened P–H centre, and the same as
  before. Identity keys never read this string and did not move. ChEMBL and
  the bundled corpora hold no such centre, and their written strings are
  byte-identical. Searches without `qopts=G` are unaffected.
- **`/identity` says when standardising a compound gave up.** A
  stored row whose standardisation did not settle, or whose rule search ran
  out of steps, was counted as a different compound beside `complete: true`;
  it now makes the answer `complete: false` with a `warning`. A query in that
  state is answered `key: null`, `complete: false`, with the reason, where it

### Still open

- **With `qopts=G`, three older stereo defects remain**, each rare in real
  data and none new: a chiral P–H or As–H centre written first in its string
  is read as its mirror image; chirality written inside `$()` is ignored; and
  one enantiomer of some dibenzo-fused systems can key two ways on
  `/identity` depending on how it is written.
- **`tautomerForms` depends on how the query is written**: `Oc1ncccc1`
  reports 2 forms and `Oc1ccccn1` 3. Two plain spellings of 3 110 molecules
  differ on 286.
- **Metals outside groups 1 and 2 are never disconnected on `/identity`**, so
  a zinc or copper salt written with bonds is not the identity of its ionic
  spelling. RDKit disconnects 42 more ChEMBL rows than we do.
- **Nitrate, perchlorate and doubly charged anions** are neutralised
  differently from RDKit when a charge parent is taken (nitrate stays an
  anion here; `[O-2]` becomes `[OH-]`). How many identities this moves on
  ChEMBL has not been measured.
- **Arthor's public instance has still not answered** (since 2026-11-09), so
  nothing here is compared with it.

## 2.2.0 — 2026-11-13

⚠ **Answers moved in this release, and one wrong answer is fixed that every
release since 0.9.0 gave.** `/identity` could answer "not held" for a compound
the collection holds; hydrogen counts now include hydrogens written as atoms;
and with stereochemistry enforced (`qopts=G`) chiral SMARTS are read as RDKit
reads them. The index format is 4 as before and an index 2.0.0–2.1.1 built is
served unchanged; nothing needs rebuilding.

### Fixed

- ⚠ **`/identity` no longer answers "not held" for a compound its collection
  holds when standardisation rewrites that compound.** The candidate search
  was the query's standardised parent read back as a pattern, which pinned
  charges, hydrogen counts and bond orders — exactly what standardisation
  changes. A row stored as drawn was never a candidate, and the answer was
  "not held", `complete: true`, `examined: 0`, with no warning. Every
  sulfoxide drawn `S=O` was affected (omeprazole, modafinil, dimethyl
  sulfoxide), and so was every compound another normalisation rule rewrites —
  charge-separated and recombined forms, amidinium and phosphonium cations —
  and salts whose uncharged parent differs from the stored charge, such as
  tetrazolates. On ChEMBL, 329 of the 338 rows a rule fires on did not find
  themselves, and 11 of a random 30 000. **Every release from 0.9.0 through
  2.1.1 has this**; a build of 0.9.0 was run and gave the same answers.
  ⚠ **A "not held" an earlier version gave for such a compound may have been
  wrong — ask again.** The candidate search now asks for the parent's atoms
  and bonds as one whole piece. Identity keys are unchanged.
- It also makes a general `/identity` query far cheaper. On a 100 000-row
  ChEMBL sample, every answer complete: benzene 9.2 s → 0.18 s, water
  10.1 s → 0.06 s, ethanol 5.1 s → 0.13 s; a drug-sized query stays near
  0.08 s. Earlier advice to keep benzene away from `/identity` is
  withdrawn. (Wall clock on a loaded laptop, not a benchmark; the whole of
  ChEMBL was not re-run.)

### Answers moved

- **Hydrogen counts include hydrogens written as atoms.** A hydrogen written
  as an atom — `[2H]`, `[3H]`, `[1H]`, a kept `[H]` — stays an atom in the
  molecule, and the SMARTS primitive `H<n>`, with bracket forms such as
  `[CH]`, did not count it on its neighbour: `[#8;H1]` matched `CO` and missed
  `[2H]OC`. It counts it now, as RDKit does; `h<n>` keeps the atom's own
  count. On the 1 373 ChEMBL molecules that write a hydrogen atom (0.047% of
  2 897 819), the 56 corpus queries and 12 hydrogen-count queries moved 307
  answers on 192 molecules, **every one toward RDKit**, and the seven queries
  the defect was found on now equal RDKit's sets exactly. A Substructure query
  given as SMILES asks for its bracket count plus the hydrogen atoms it names:
  `C[NH2+]C` finds `[2H][NH+](C)C`. **Molecules without a hydrogen atom answer
  exactly as before** — the pinned hit sets, and a 100 000-molecule ChEMBL
  sample on both query paths. Charge parents, identity keys and tautomer forms
  are unchanged.
- **With stereochemistry enforced (`qopts=G`, `geometry=`), a chiral SMARTS is
  read as RDKit reads it. This moves answers on ordinary molecules.** The
  hydrogen of `[C@@H]` is its stereo hydrogen; that of `[C@@;H1]`,
  `[C@@H;!R]`, `[C@@H,N]` or `[C@@h1]` is not. A query naming three
  neighbours of a centre reads the target's fourth — its own hydrogen, or the
  neighbour the query left unnamed — as its last, where before such a query
  matched both enantiomers. Measured against RDKit with chirality on: over
  170 000 rows (34 chiral queries × 5 000 chiral ChEMBL molecules) 2 864
  answers moved and every row now equals RDKit's; over a 35 376-row grid of
  bracket forms 9 617 moved and every row equals it. **No answer moved away
  from RDKit** in any population, including about 494 000 rows an independent
  review assembled. A chiral query written as SMILES, and every search
  without `G`, answers as before; the release's own check — amphetamine over
  the 3 004 drugs, 207 unlocked and 101 with `G` — is unchanged.

### Changed

- **The work limit on reading a molecule is 10⁸ units, half of 2.1.1's.** It
  is counted work, not time, and on the small host the public demo runs on a
  refusal at the old limit took about 1.9 s. Measured over the whole of
  PubChem, 124 469 489 molecules: exactly one is over either limit — thirty
  benzene rings joined into one macrocycle, which 2.1.0 took 103 s to index —
  and the next costliest spends 71% of the new one. The 4 996 tautomer
  reports compared for 2.1.1 are unchanged. ⚠ A single ring of 4 096 atoms,
  read at the old limit, is now refused.

### Known limitations

- ⚠ **`/identity` does not see through hydrogens written as atoms.** A query
  or a row spelled with `[H]` atoms — as some sketchers and molfile exports
  write them — gets a different key from the same compound written without,
  so each is "not held" against the other. Older than this release; not
  fixed in it.
- ⚠ **A ring sulfoxide written as SMARTS matches the wrong enantiomer under
  `G`.** `C1CCC(C)[S@@]1=O` against `C[C@H]1CCC[S@@]1=O` answers yes here and
  no in RDKit. Older, unchanged by this release; a sulfoxide outside a ring,
  and the same query written as SMILES, are not affected.
- **A SMILES query is stricter than RDKit's reading of one**, by
  construction: it asks for the aromaticity and the bracket hydrogens it
  writes, so `C` does not find benzene's carbons and `C[NH3+]` does not find
  tetramethylammonium. And a radical written in a SMILES query — `[C]` — is
  read as any aliphatic carbon, where RDKit matches it to nothing
  closed-shell.
- A SMILES query for a silane does not count a deuterium on the silicon
  (`C[SiH3]` does not find `[2H][SiH2]C`, which RDKit does).
- `/identity` still differs from RDKit's charge parent on metals bonded
  covalently (`CC(=O)O[Na]` is not acetic acid here).
- What "correct" means for `G`: it is RDKit as run — `G` is this server's own
  letter — and RDKit's rule was inferred from its answers on the populations
  above, not read from its source.
- **Arthor has still not been compared with 2.x**; the public instance has
  not answered since 2026-11-09, so its reading of hydrogen counts is not
  known.

## 2.1.1 — 2026-11-13

⚠ **A fix for the limitation 2.1.0 shipped with: reading a query now has a
bound of its own.** In 2.0.0 and 2.1.0, some heavily fused ring systems inside
every query limit took seconds to tens of seconds of one core to read, before
the search's deadline was consulted — on a search, on `/identity`, and on the
tautomer report an empty answer brings. Upgrade if the port is reachable by
anyone you would not hand a shell. No answer moved on any corpus we run, and
an index 2.0.0 or 2.1.0 built is served unchanged.

### Fixed

- **Perceiving a molecule's rings and aromaticity is held to 2·10⁸ units of
  counted work**, charged before the work is done and before its memory is
  taken. A query past it is a `400` naming the limit. The worst query we could
  construct is refused in about 0.4 s and 150 MB on an Apple-silicon laptop;
  before, a 23 KB query inside every other limit took 29.5 s and 2 GB to
  refuse there. ⚠ The limit is a count of work, not a time: on the small
  x86-64 host the public demo runs on, a refusal took about 1.9 s.
- **The tautomer report and `/identity` no longer perceive the same molecule
  over and over.** A report perceives the rings once and each state's
  aromaticity once; an `/identity` key works within one allowance. Two
  requests that took 21.7 s and 25.8 s take under a second. On real
  molecules it is simply faster: the slowest tautomer report among 4 996
  compared took 0.59 s against 22.1 s.
- **Running out of that work is said, not guessed.** A tautomer report that
  stops is a floor, `/identity` answers `complete: false` with the reason, and
  a stored row too costly to read counts as undecided rather than as absent.
- The `R` and chain locks of `qopts` no longer perceive a query's whole ring
  set to learn which bonds are in a ring: one SMARTS under `qopts=R` took
  3.7 s and 455 MB.
- A non-ASCII character in a query is named as itself in the error: `é` was
  reported as `Ã`.
- The beta editor inherits the bound: a drawing that held the page for more
  than two minutes is now refused with a reason.

### What did not move, and how that was checked

- **Hit sets**: the 168 pinned rows, the 282 PAINS rows, candidate order and
  identity keys are unchanged.
- **ChEMBL, 2 897 819 molecules**: read back to the same digest, with the same
  13 refused; the costliest, a C60 derivative, spends 1.9% of the new limit.
- **Tautomer reports**: 4 996 queries — the 884 costliest in ChEMBL, and
  molecules with stereocentres, charges, isotopes, several fragments and
  zwitterions — give the same 70 292 forms, string for string, with the same
  `complete`.

### Known limitations

- ⚠ **The limit binds a collection too.** A row that costs more than the limit
  to read is refused at build — counted and named with the other refused rows —
  where 2.1.0 read it slowly. ChEMBL has none. **PubChem has not been run
  against it**, and a fullerene much heavier than C60 could be refused, or
  report an incomplete set of tautomers where it was complete.
- ⚠ **The count depends on how a molecule is written**, by up to about a third
  on the shapes that reach the limit: exactly at the edge, one spelling of a
  compound is read and another refused. Nothing real is near the edge.
- Synthetic molecules that were read in under a second can now be refused — a
  2 000-atom ring carrying ten fused benzene rings, for one.
- ⚠ **`/identity` answers "not held" for a sulfoxide the collection holds**,
  with `complete: true`. Found on 2026-11-12, seen on a small index for
  omeprazole, modafinil and dimethyl sulfoxide, and not fixed here. Until it
  is, do not read an `/identity` "not held" as final for a compound with an
  S=O group; a substructure search for it is unaffected.
- **Arthor has still not been compared with 2.x**; the public instance has not
  answered since 2026-11-09.

## 2.1.0 — 2026-11-12

Two things in the search page's drawing panel, and nothing in the engine: no
answer moved, the index format is 4 as before, and an index 2.0.0 built is
served unchanged. The wire is the same; one setting is new.

### Added

- **A structure editor of our own, marked `beta`.** The switch under the
  drawing panel reads `JSME | moleculo`. The second is ours: a drawing surface
  whose chemistry — the hydrogens on a label, the SMILES it writes — is this
  engine's own parser, perception and writer compiled to WebAssembly, so a
  drawing is read by the code that searches it. It wears the page's colours,
  it is inside the binary (117 KB) and it needs no flag. ⚠ **It is new and
  narrower than JSME**: it writes SMILES only — no stereochemistry, no
  isotopes, no query features — and holds a drawing to 80 atoms. A structure
  read into it that carries something it cannot draw is drawn without it; the
  note under the editor says what was left out, and the query field is left
  as typed until you draw. JSME is still what opens first.
- **Ketcher as a further editor, if you bring it**: `--ketcher-dir <directory>`
  (`MOLECULO_KETCHER_DIR`) pointing at an unpacked
  [Ketcher](https://github.com/epam/ketcher) standalone release adds `Ketcher`
  to the switch. It is Apache-2.0 and **not shipped with moleculo** — 35 MB
  zipped, six times this binary — so the server only reads the directory, and
  refuses to start if it holds no `index.html`. Tried with
  `ketcher-standalone-3.18.0.zip`. With Ketcher the field receives SMILES, or
  SMARTS when the search type is SMARTS. ⚠ The directory is served with the
  page's origin: put there only what you would run. Without the flag the page
  asks nothing new of anyone.

### Changed

- The binary is larger by the editor: 5.6 MB → 5.8 MB on macOS arm64.
- `THIRD-PARTY-LICENSES` lists eight more packages — what the editor's
  WebAssembly links, all MIT or Apache-2.0.

### Known limitations

- ⚠ **Reading a query has no time bound of its own**, and this release does not
  fix it. Ring and aromaticity perception run before a search's deadline is
  consulted, and some heavily fused ring systems inside the query limits take
  seconds to tens of seconds of one core — on a search, on `/identity`, and on
  the tautomer report. It was found on 2026-11-12 while the editor was being
  reviewed, it is in every release so far, and nothing among 2.9 M ChEMBL
  molecules comes near it. A fix is in review for a patch release.
- The editor was checked in Chrome with a mouse. Touch, and other browsers,
  were not.
- Ketcher was tried in one version, 3.18.0, in Chrome.
- **Arthor has still not been compared with 2.x**, and its option letters were
  not asked for this release either: the public instance has not answered
  since 2026-11-09.

## 2.0.0 — 2026-11-11

⚠ **2.0 does not serve a 1.x index (format 3) until it is converted with
`moleculo index migrate`.** 1.1.0 cannot read what 2.0 writes, so convert after
the binary is replaced, not before. What 2.0 changed against 1.x, and what 2.x
promises, is in [`COMPATIBILITY.md`](COMPATIBILITY.md); the release candidates
below, rc.1 first, say what changed on the way.

⚠ **The licence changes from 2.0.0: free for academic, non-profit and personal
non-commercial use; commercial use needs a paid licence.** A company may
evaluate moleculo free for 30 days; beyond that, commercial use — including a
company's internal research, contract research, and research funded by a
company that receives rights in the results — needs a commercial licence
(denyzhirkov@gmail.com). `LICENSE` now ships inside every archive. Copies of versions up to
and including 2.0.0-rc.4 remain under the licence they were distributed with,
which allowed commercial use; its text is kept as `LICENSE-pre-2.0`.

⚠ **2.0.0 has not been compared with Arthor**, on time to the first page or on
exhaustive throughput. That comparison was named as owed before 2.0.0; the
public instance has not answered since 2026-11-09, and 2.0.0 ships without it
by the owner's decision. Every figure README sets beside Arthor's was measured
on 1.x and index format 3. It is the first item under *Known limitations*.

**The 2.0 speed claim is measured, and both bars are met.** On the first
1 000 000 rows of PubChem, one thread, six alternating rounds against 1.1.0's
scan: **2.09× summed over the 56 corpus queries** (bar 2×), and **11.09×,
10.84× and 11.75× on `[R2]`, `[r5]` and `[r6]`** (bar 10× each), each side's own
spread 1.4–3.2%. Equal work first: 999 972 rows each side, every one verified,
the same hits on 55 of 56 queries (`[R2]` moved deliberately, 397 920 → 396 669).
The search path measured is rc.4's, which 2.0.0 does not change.

### Fixed

**A database named twice in one request is searched once.** `/dt/mcule,mcule/search`
searched mcule twice: every structural hit appeared twice, every similarity row
sat beside its own copy, and `recordsTotal` counted the database twice. A
repeat is now dropped and the first mention keeps its place, so the answer is
exactly the one `/dt/mcule/search` gives — the same for `identity`. A
database spread over parts on several machines, named twice, used to be
refused (`… is a database of parts and answers on its own; name it alone`); it is now answered like any
other repeat. Naming it beside a *different* database is still refused.

**A sharded rebuild without `--replace` could corrupt the database it refused
to touch.** `index build --shards N` over an existing database refuses a shard
that is already there, correctly — but the refusal was per shard, and that let
two different mismatches through it: asking for a *different shard count*
built the extra shards for real, beside the refused old ones, and reported the
result "unchanged and complete" — a database with duplicate rows, called
complete. Asking for a *different generation* refused every old shard (their
generation is not the one asked for) and then rewrote the database's shard
list from what matched that new generation — nothing did, so the list became
empty, silently. Both are pre-existing; what changed is that round 1 of review
caught the first while fixing a merely misleading message, and the second
while fixing the first. The whole build is now checked against what already
exists — shard count, generation, and whether every shard that would be
touched is actually there — **before a single shard is built**, so a mismatch
refuses everything and touches nothing; `--replace` is still the way to
rebuild a different layout, and still needs a higher generation. Asking for
exactly the layout that is already there now says so and builds nothing,
rather than a page of per-shard "FAILED" lines.

`--resume` goes through that check, not around it — and the check's first
version did not see the flag at all (review round 2): a build killed partway,
the case the flag exists for, was refused as a mismatch with no reason given;
a lost shard directory could not be rebuilt; and a resume over a complete
database exited 1 where it had exited 0 saying everything was already built,
which turns a retry-until-success script into a loop. All three are restored:
the sealed shards are kept, the missing ones built and `database.json`
rewritten from the disk — which is also the repair the 0.10.0 notes promise
for an emptied manifest — and a complete database is a success that builds
nothing. A refusal that gave no reason now names the shards that are not built
and the flag. What the flag does not do is skip the check: a shard sealed at
another generation, something that is not a shard, a shard sealed outside the
asked range — read off the disk, not only `database.json`, since a killed
build has no manifest yet — and a shard built from a different division of the
input (a different `--shards`, wider or narrower) still refuse the whole build
before anything is touched. Continuing any of those would have built shards
from one division of the input beside shards from another: the duplicate-row
defect above, reached through the flag. A different division is seen two ways,
and either refuses. A sealed shard holding more molecules than its asked range
has lines cannot have been built from it; alone, rejected rows hid that — a
shard counts only the rows it kept — so 1 700 lines with one in twelve
unparseable, built as 16 shards and resumed as 17, exited 0 with 91 duplicate
rows from a database that had never been killed (review round 3). So the
shard's first and last stored record are also compared with the first and last
line the builder would store from its range, by the builder's own rule for
which lines become rows; alone, an input of identical lines hid *that* — 40
copies of one line, built as 2 shards and resumed as 4, exited 0 with 59 rows
(review round 4) — which the count sees. ⚠ What neither sees: an input whose
bytes changed since the shards were built, which remains the flag's contract,
and a shard whose boundary lines read the same as its new range's while it
holds no more molecules than the range has lines — repeated lines over a finer
earlier division. Without `--resume`, a database already complete at the asked
layout still exits 1, as a single-shard build refusing an occupied destination
does.

**`moleculo --help` caught up with the CLI.** It was missing `--bind`,
`--enable-upload`, `--enable-index-control`, `--no-tautomer-report` and
`--max-upload-bytes`, broke one sentence mid-word, still said the server
"listens on loopback only" after `--bind` shipped, and named no environment
variable though `serve`'s settings table existed for exactly that; `index
append`'s line was missing `--notify`, and the build-only flags it silently
accepted and ignored (`--shard`, `--generation`, `--replace`, `--resume`) are
now refused by name instead.

**`POST /dt/{db}/search` and `/identity` read a form body.** The body was never
read: `POST` took its parameters from the query string alone, so
`curl -X POST --data-urlencode query=…` was a plain-text `400`, ``Failed to
deserialize query string: missing field `query` `` — on the route that exists
for a query too long for a URL. An `application/x-www-form-urlencoded` body is
now read together with the query string; a parameter given in both with
different values is a `400` naming it. Any other non-empty body, JSON included,
is ignored as before when the query string carries `query`, and is a `415` when
it does not, since it was evidently meant to carry it. A body is held to 1 MiB,
a `413` past it, and a request to 256 parameters, query string and body
together, a `400` past them. A parameter that cannot be read — `query` missing,
`start=abc` — is now a `400 Invalid Query` in Arthor's error shape on `GET` as
well, where it was axum's plain text. A coordinator forwards the merged
parameters to its parts in the URL up to 8 000 bytes and as a form body past
that; a part that refuses the body is asked once more in the URL. ⚠ **Upgrade
the parts before the coordinator**: a part on rc.4 or earlier reads only the
query string, and the retry puts a query longer than about 8 KB back in a URL,
which a proxy between the two may refuse.

**`identity` answers a match's row id, not its position in its shard.** A
match's `id` was the row's position inside its shard, so on a sharded database
two matches from different shards could carry the same `id`, and none joined
with a search's results, whose second column is the row id
`(shard << 32) | local`. On a `--shards 2` database aspirin and its lysine salt
both read `id: 0`; they now read `0` and `4294967296`, the numbers a search
gives them. On a database of one shard nothing changes. `index append` makes
any database sharded.

## 2.0.0-rc.4 — 2026-11-10

**The fourth release candidate for 2.0: one change to the search page.** It
reads every index an earlier 2.0 candidate built, unchanged — format 4, no
rebuild and no migration. What 2.0.0 still waits for is as rc.1 said: the
1 000 000-row speed run on the release binary and the comparison with Arthor.

### Changed

**The structure view shows the whole SMILES.** Under a zoomed structure the
SMILES was held to two lines beside the copy button and scrolled inside them,
so a long record — a glycoside, inositol hexanicotinate at 126 characters —
could not be read at a glance. It now has a row of its own and wraps to its
full length; only a string of thousands of characters is still capped, at
40% of the window's height, so the view never runs off the screen.

## 2.0.0-rc.3 — 2026-11-10

**The third release candidate for 2.0: one fix to the search page.** It reads
every index 2.0.0-rc.1 and rc.2 built, unchanged — format 4, no rebuild and no
migration. What 2.0.0 still waits for is as rc.1 said: the 1 000 000-row speed
run on the release binary and the comparison with Arthor.

### Fixed

**A new search on the search page could leave its results as grey placeholder
rows.** The count above them was right; the rows never came. It happened when
the new answer's first page held the same rows as the one already shown — the
same query run again, or a collection added after the first search (SMARTS
`COC` over mcule, then over mcule, real-space and world-drugs, whose first 250
rows are mcule's either way). The page skipped redrawing a table it had
already cleared. It now always draws the answer to a new search. Nothing
changed in what the server answers.

## 2.0.0-rc.2 — 2026-11-09

**The second release candidate for 2.0: one fix to similarity over several
databases.** It reads every index 2.0.0-rc.1 built, unchanged — format 4, no
rebuild and no migration. What 2.0.0 still waits for is as rc.1 said: the
1 000 000-row speed run on the release binary and the comparison with Arthor,
whose public instance did not answer on 2026-11-09.

### Answers moved

**A similarity search over several databases is one ranking.** Each
database's best rows used to follow the previous database's, so the first page
of `/dt/world-drugs,mcule/search` was world-drugs' ranking alone: for aspirin,
mcule's best match (0.318) was missing from a 20-row page whose 19th row scored
0.317. The rows of every database named are now ranked together, ties falling
to the order the databases are named in and then to the row, and the exact
first 1 000 rows (2.0.0-rc.1) are the first 1 000 of that one ranking rather
than of each database. The answer is the one a single database holding the
collections, in that order, gives — row for row, held by a test over two of
the test corpora. Counts, histograms and searches over one database do not
move. Databases whose fingerprints differ in width **or radius** are refused
together; the radius is new, since the exact scores compare identifiers. The
`warning` on a page past the exact head now reads "rows past the first 1000 are
ranked…" — it said "of a database", which was true only of one.

## 2.0.0-rc.1 — 2026-11-09

⚠ **2.0 does not serve a 1.x index (format 3) until it is converted with `moleculo index migrate`.**

**The release candidate for 2.0. Two measurements are owed before 2.0.0.**

- **The speed claim on the population its bar names.** Against 1.1.0's scan,
  on one thread, over the first 200 000 rows of PubChem, the 56 corpus queries
  ran **2.12× faster** summed, and each of the three ring queries `[R2]`,
  `[r5]` and `[r6]` at least **10.83×** faster. That was measured on
  2026-10-31, on the development tree of that day (`4db6cff` with the ring
  lookups merged), and this release has changed the scan path since: the
  search keeps its state on the heap past 256 placed atoms (below), and a
  store's blocks are held to stricter checks as they are read. The bar names the first 1 000 000 rows. That run is
  owed, and it will be taken on the release binary; until it is done, these
  figures are an indication.
- **The comparison with Arthor**, on time to the first page and on exhaustive
  throughput. Every figure README sets beside Arthor's was measured on 1.x and
  index format 3, and the public instance it was measured against did not
  answer when last tried, on 2026-11-09.

Everything 2.0 breaks against 1.x, and what 2.x promises, is in
[`COMPATIBILITY.md`](COMPATIBILITY.md).

### Upgrading an index

**`moleculo index migrate <database>` converts a 1.x index to 2.0's format in
place**, from the input lines the index already holds — no input file needed.
Row identifiers, records and deletions are kept; the result is what a fresh 2.0
build of the same lines writes, so it gives 2.0's answers. It is resumable and
swaps one shard at a time. See *Upgrading a 1.x index to 2.0* in the README.

**A 2.0 shard records which chemistry rules built it, and one built under
older rules is served as built and named.** Its index entries in `/dt/data`
carry an extra `perception` field holding the version it was built with, and
the server logs one warning per such shard when it opens the database. A
current shard carries no such field, so `/dt/data` is unchanged for it.
Searches over such a shard are complete under the rules it was built with and
carry no warning. Rebuild the shard from its input to take the new rules.

### Index format 4

**Every store carries a checksum, and it is checked as the store is read.**
`mol.pack` has a CRC-32C per block; `fp.col` its zstd frame checksums, or
`fp.sum` under `--fp-codec none`; `popcount.col` its `popcount.sum`; `smi.blk`
its zstd frame checksums, or `smi.sum` under `--codec none`; the offset tables
and `deleted.roar` a CRC-32C each, checked when the shard opens. 1.1.0 found
damage only where it broke a record's length, so a flipped bit inside a
fingerprint read as a different fingerprint and moved the scores. That is
found now, and the shard is served as missing, as for any other damage.
[`INDEX-FORMAT.md`](INDEX-FORMAT.md) lists every checksum.

**There is no screening index, so every substructure search scans.** A 1.x
shard carried an index of the path features its molecules hold, and since
0.16.0 a substructure search could use it to skip the rows without a rare
feature the query needed. On an
8 476 919-row PubChem shard it planned one of the 56 corpus queries, and it
cost 12–17 bytes a molecule on the three shards measured. `index build
--screen-codec` goes with it: passing it is now an error. An empty answer
still names the fragment the database lacks, from the feature counts each
shard keeps in its manifest.

**The molecule store is LZ4, in blocks of 256 molecules.** The first 1 000 000
rows of PubChem build to 84.9 bytes a molecule, of which the molecule store is
40.1, in ten files.

**`index build --codec` now chooses the record store's codec only.** In 1.x it
covered the molecule store too; in format 4 the molecule store is always LZ4
HC, so `--codec none` no longer gives an uncompressed one.

**Format 4 is frozen from this release on.** A shard 2.0.0-rc.1 builds is
expected to open in 2.0.0 unchanged. Should anything before 2.0.0 have to change
the format, it becomes version 5, announced in the first line of that release's
entry, and a shard built by this release then needs `index migrate` — the
no-migration promise of `COMPATIBILITY.md` starts at 2.0.0.

### Answers moved

**A similarity ranking's first 1 000 rows are scored exactly.** The search
still scores every molecule by its 512-bit folded fingerprint, which is what
makes the count and the histogram cover the whole collection, but folding
lets unrelated features share a bit, and for a small query that can decide
the ranking: `COC` over a 12 000-molecule sample ranked first a bipyridine
that shares nothing with it. Each database's first 1 000 rows are now scored
again from their unfolded features and re-ordered by that score, so a row
whose score was only collisions scores 0 and drops. Below row 1 000 the
order and the scores are still the folded ones, and a page that reaches
there says so in `warning`. Manhattan is unchanged. The re-scoring costs
about 8 ms per search, whatever the database size; on 500 000 molecules that
more than doubled it, 54 → 120 ms for 8 queries.

**`R<n>` and `r<n>` no longer depend on how a molecule was written.** They
used to count the rings of a minimal ring basis, and which of two equal rings
the basis held depended on the spelling: on 21 of 22 fullerene-type cages and
on about 1 in 100 ordinary PubChem molecules (bridged bicyclics, adamantanes,
quinuclidines). They now count every relevant cycle, meaning every ring that
is not a sum of smaller ones, which depends only on the structure. A ring
system with exponentially many equal rings, such as a cyclodextrin, counts
each such family once. Against RDKit, the share of molecules
where any atom's `R` or `r` differs fell from 255 to 5 in 22 423 across the
three test corpora. The five that remain are named in the documentation: in
each, RDKit keeps one of two equal rings. In the pinned query set, one answer
moved: `[R2]` over the REAL Space sample lost three cubanes, whose atoms all lie
on three faces. Over the first 200 000 rows of PubChem (199 977 molecules),
1.1.0 and this release's development tree of 2026-10-31 returned identical
hits on 55 of the 56 corpus queries, and `[R2]` went from 69 421 hits to
69 332. On prismanes and fully fused belts (cyclacenes, carbon
nanobelts) we now count the end rings or rims, and RDKit does not: it leaves
part of the ring structure uncounted. Aromaticity, `identity` and
the molfile's 2D layout still use the ring basis.

### Search time limits

- **Several databases named in one search now share one `--max-seconds`
  bound.** The limit used to apply to each database separately, so a search
  over three databases could run for three times the limit. The README's "per
  search" now describes what happens.
- **A search that meets a damaged shard and is rerun without it keeps its
  deadline.** Each rerun used to start a fresh `--max-seconds`, and up to eight
  reruns are allowed. A rerun with no time left answers as a search that ran
  out of time: a similarity search returns `503 Search Timeout`, and a
  substructure, SMARTS or formula search returns the count so far with
  `hasMore`. The background count keeps its own `--max-seconds`, so polling
  still reaches the full answer.
- **Similarity searches that arrive together are scored in one pass, and each
  still answers by its own `--max-seconds`.** The pass runs under the deadline
  of the search in it with the most time, and a search whose time runs out
  while it waits for a pass gets `503 Search Timeout` then, not when the pass
  ends. It used to stop at the deadline of the request that started it, which
  could time out a search that still had time left — and that request was held
  until no more searches were arriving, however long that took.

### Query bounds

- **A query past 4 096 atoms, or past 512 aromatic atoms counted either as
  written or after aromaticity is perceived, is a `400 Invalid Query`** with the
  limit named in `detail`. This applies to SMILES and SMARTS on every route that
  reads a query: substructure, SMARTS, similarity and `identity`. Such queries
  used to hold a core for seconds to minutes before any time limit applied (a
  4 002-atom aromatic ring took 57 s), and answered in the end. The largest real
  molecules sit far below the limits (ChEMBL: 855 atoms, 400 aromatic). A
  collection is still read without them. The aromatic limit is read on a
  SMILES query; a SMARTS query is held to the atom limit and to the three
  below.
- **A SMARTS expression nested more than 256 levels, more than two levels of
  `$()` (`$($(C))` is read, `$($($(C)))` is not), or more than 128 atoms inside
  all of a query's `$()` together, is a `400 Invalid Query`** naming the limit. Every walk over a
  query recursed once per level, so a few hundred kilobytes of `[*;*;*;…]`
  overflowed a thread's stack, and a stack overflow does not fail one request:
  it stops the whole server. Each `$()` level multiplies the work below it,
  which is why that limit is two.
- **Fixed: a query thousands of atoms long could stop the server.** Matching
  took one stack frame per query atom placed, so such a query against a
  molecule as long overflowed a worker's stack. Past 256 placed atoms the
  search now keeps its state on the heap. Answers, mappings and step counts
  are the same as before, compared on every corpus query over world-drugs.
- **`identity` says when it could not compare.** A query whose canonical search
  reaches its work budget answers `key: null`, `complete: false` and a
  `warning`, where it used to answer an empty `matches` beside
  `complete: true`. A candidate row that cannot be keyed makes the answer
  `complete: false`, with the count in `warning`. The budget is counted, not
  timed, so a `key: null` answer does not change when retried. No ChEMBL or
  PubChem-sample molecule lost its key. A 161-atom alkane dendrimer and a
  1 000-atom ring did.
- **The tautomer note on an empty search answer may be a floor.** It runs under
  a counted work budget, so it answers the same way on every machine. When the
  budget stops it, `tautomerFormsComplete` is `false` and the summary says "at
  least". On a 1-in-100 ChEMBL sample, 0.19% of reports that used to be
  complete are now floors.

### Also fixed

- **A hit whose record cannot be read retires its shard.** A result page
  rendered such a hit as a row with an empty `SMILES` column, with the count
  whole and no warning, and the shard kept serving. Now the shard is served as
  missing and the request is answered from the rest, with the warning naming
  it, exactly as for damage a scan meets.
- **A `database.json` that lists a shard twice is refused.** 1.x opened the
  shard twice and served its rows twice: a list of `[0, 1, 1]` served 438 rows
  of a 300-row collection. A list out of ascending order, or one naming a
  shard id of 2³¹ or more, is refused too, by the server and by `index
  append`, `migrate` and `inspect`. Only that database goes out of service.
  Every build, append and migration writes the list ascending, so only a file
  edited by hand is affected.
- **Two reloads at once no longer build the same source twice.** With
  `--build-dir`, two overlapping `POST /admin/reload` requests could both find
  the same new `.smi` and both start building it, and the second removed the
  staging directory the first was still writing. A reload that finds a build
  under way now waits for it, then answers as usual.
- **An `index append` killed in the middle of its swap is finished by the next
  one.** Appending to a single-shard database swaps the new layout in with two
  renames. Killed between them, the database was absent under its own name,
  and the next append stopped because it could not read it. The next append
  now finishes that state, after proving by file identity that the two
  directories are the halves of one append. Any other leftover state is
  refused, with what each directory holds named and nothing moved. README §
  *Adding to a database without rebuilding it* has the details.

## 1.1.0 — 2026-10-02

⚠ **The x86-64 build now needs an `x86-64-v2` CPU**: `POPCNT` and SSE4.2, which
means any Intel processor since 2008 and any AMD since 2011. RHEL 9 already
requires the same. An older processor stops with `Illegal instruction` at
startup; it does not give wrong answers. The server logs
`similarity kernel: popcnt` when it starts. No rebuild is needed, and no answer
moved: none of the pinned hit sets changed.

**Similarity is faster: −28.3% per search with `--fp-codec none` and −4.1% with
the default `zstd`** (`perf-compare.sh` on this machine, with every other
benchmark inside its own spread). The fingerprints are now read in place
instead of being copied, and the 512-bit comparison is laid out at its fixed
width so the compiler can vectorise it. Scores are unchanged bit for bit: every
row was checked against the reference at three widths and with both codecs.
⚠ With the default codec, about 85% of a similarity scan is decompression,
which is why the default moves less. A faster fingerprint encoding is planned
for 2.0.

**Fixed: a damaged index answered as though it were whole.** An index opens
without reading its stores end to end. When a search walked into a damaged
block, it stopped there and returned what it had: one overwritten byte made a
similarity search score 2 003 of 3 004 rows, with no warning. A selective
search could return no hits at all. Now the first search that finds damage
logs the file, the block and what was wrong, once, at error level. The shard
is then **served as missing**, exactly as a shard whose directory has gone:
answers cover the remaining shards, the warning names the damaged one, and a
database with no shards left is refused. A rebuilt shard serves again at the
next reload or restart. `index delete` refuses to run over a damaged store
rather than reporting identifiers as not found. ⚠ **Not yet detected**: damage
that leaves a record's length intact, such as a flipped bit inside a
fingerprint. Block checksums for that are in the 2.0 index format.

**Also fixed.**
- If one of a parallel scan's worker threads failed, the blocks it was
  scanning were silently dropped, and the answer counted fewer rows than it
  claimed. Such a search now returns `500 Internal Error` instead of a short
  answer.
- Logs written to a file, journald or `docker logs` contained terminal colour
  codes. Colour is now used only when the output is a terminal.

## 1.0.0 — 2026-10-02

**The first major release. The code is identical to 1.0.0-rc.1; only the
version number changed.** No rebuild is needed, and no answer moved. Every
index built since 0.8.0 opens.

**What the number promises is [`COMPATIBILITY.md`](COMPATIBILITY.md)**, and
here is the short form. For all of 1.x, the wire, the command line, the
configuration, index format v3 and the metric names stay as they are. A
chemistry fix that changes an answer can only ship in a minor release, and
only under its own *Answers moved* heading; a patch release never changes an
answer. What counts as a ring will not change before 2.0.

**Upgrading from 0.x.** Nothing to rebuild and nothing to reconfigure. If you
skip 0.24.0, read its entry: the row column changed on databases with more
than one shard. If you run parts, upgrade them before the coordinator. Then
read the 1.0.0-rc.1 entry below, which lists everything new in 1.0.

**What 1.0 does not claim.** The largest collection served from one machine
is 124 427 347 molecules. A billion-molecule run was in the original
definition of done; it is deferred to 1.x by decision, and has not been done.
Throughput across two machines has not been measured. And as before, **there
is no authentication**: the port is the security boundary (README §
*Security*).

## 1.0.0-rc.1 — 2026-09-25

**The release candidate for 1.0. No rebuild, no answer moved, and from here the
version number is a promise: [`COMPATIBILITY.md`](COMPATIBILITY.md) says what
it covers.** In short: the wire, the command line, the configuration, index
format v3 and the metric names are stable for all of 1.x. A chemistry fix may
change an answer in a minor release, and only under an *Answers moved* heading.
The ring basis will not change before 2.0.

⚠ **Fixed: under full load, the server could not answer anything else.**
Searches did their blocking work on the threads that answer every request.
That work is the wait for a search slot, the similarity scan, the wait for
first results and the rendering. A reload did the same while building. The
search pool defaults to one search per core, and so does the thread count, so
when every slot was busy even a request that needs no slot had to wait. That
included a health probe, and an orchestrator kills a server whose probe fails.
Blocking work now runs on threads of its own. A server whose every slot is busy
answers its probes in milliseconds.

**A stop drains instead of killing.** `SIGTERM` or `SIGINT` first makes
`/readyz` answer `503` for `--shutdown-delay-seconds` (default 0) while the
server still accepts. Then it accepts nothing new, and lets what is in flight
finish for up to `--shutdown-grace-seconds` (default 30). The log says whether
every connection closed or the grace ran out. A second signal exits at once
with `130`. ⚠ **Give your supervisor longer than delay plus grace.** Docker's
default is 10 seconds: use `docker stop -t 40`.

**Probes and metrics.** `/healthz` is liveness and `/readyz` is readiness. A
degraded database does not fail readiness, so one missing shard does not take
the others out of rotation. `/metrics` is Prometheus text. It counts requests
by route template, method and status, with a duration histogram, plus searches
by type and status, pool occupancy, and live rows and degraded state per
database. ⚠ No label is taken from what a client sends: routes are templates,
methods are one of seven or `other`, and databases are the ones you serve.
**No metric carries a query.** README § *Operating it* has Kubernetes and
systemd examples.

**`--access-log`** writes one line per request: method, route template,
database, status and time. ⚠ **It never logs the query.** A test drives real
searches and finds the query in the log zero times. Off by default.

**Fixed: an interrupted upload could be built as a truncated collection.**
`POST /dt/upload` wrote straight to `<name>.smi`, which is the name
`--build-dir` builds. An upload that was cut off by a kill or a full disk left
a truncated file, and the next reload served it as a database. Now an upload
is written under a hidden name and moved into place only when it is complete.
A hidden file that nobody has written to for ten minutes is treated as
abandoned and removed. On a filesystem without hard links, such as exFAT, SMB
or most FUSE mounts, it is renamed into place instead.

**Smaller things.** `moleculo --version`. A request whose handler fails
answers `500 Internal Error` in the usual error shape; before, the connection
was dropped. The container image has a `HEALTHCHECK` on `/readyz` and an
explicit `STOPSIGNAL`. The README's settings table was missing four settings:
it is now complete and checked against the parser by a test.

**What is not known, and not promised.** The largest collection served from one
machine is still 124 427 347 molecules. The billion-molecule run is moved to
1.x by decision, not done. Nothing has been measured on two machines. A drain's
count of requests in flight is a floor: a client that has sent half a request
holds a connection with nothing being answered.

## 0.24.0 — 2026-09-25

**No rebuild. The index format is written down, a coordinator can tell when its
parts run different builds, and the row column in a result is now unique across
the whole database.**

**The index format is specified: [`INDEX-FORMAT.md`](INDEX-FORMAT.md).** It
covers the header, the file kinds, `database.json`, the manifest, the block
store, the row id and the deletion bitmap. That is enough to write a program
that lists what a database holds without this software. To test it, a reader
was written from the document alone, with no access to the source. It agrees
with `index inspect` on every shard, and with a served search on the hash of
the live identifiers, including on a database that had been appended to and
deleted from. **Version 3 is frozen.** It is the format 0.8.0 introduced, so
nothing you have built needs rebuilding.

**`geometry=1` is the `qopts=G` lock under a parameter name of our own.** Both
spellings resolve to the same lock. ⚠ **Keep writing `qopts=G`.** Arthor ignores
parameters it does not know, so a client that sends `geometry=1` to Arthor gets
an unlocked answer and no error. `qopts=G` gets a `400` there, which is the
answer you want. The parameter exists for the day Arthor gives `G` a meaning of
its own. `qopts=G&geometry=0`, a value other than `1` or `0`, and `geometry` on
a similarity search are each a `400`.

**Every response carries `x-moleculo-version`, and a coordinator warns when a
part runs a different build.** A merged answer names the part and both versions
in `warning`. It warns rather than refuses, so you can upgrade machines one at a
time and the database keeps serving. ⚠ Read the warning anyway. A 0.23.0 part
ignores `geometry=1` completely and returns the unlocked answer: 207 rows where
this build returns 101 on the same index. Parts older than this release send no
version at all, and the coordinator names them for that too. **Upgrade the parts
before the coordinator**, or accept that the warning fires until you have.

⚠ **The second column of a result is now the row id,
`(shard << 32) | local`.** On a single-shard database, which is the default,
that is the same number as before, and every recorded fixture still passes. On a
database with several shards, rows after the first shard now carry values from
4 294 967 296 up. Before, the column restarted at 0 in each shard, and the page
keys a marked molecule by that column. So marking a row in one shard could
silently unmark a different molecule in another. Two clicks on a two-shard
database used to leave **0** marks and now leave **2**. Arthor restarts its
numbering per index part, so this is a deliberate divergence from it. If you
kept those numbers anywhere, switch to the identifier: a row id is only valid
within one index generation. A mark saved in the page by an earlier release on
a multi-shard database still exports the right molecule, but it can highlight
the wrong row. Clear marks once after upgrading.

**What is not known.** Nothing about two parts on two *machines* has been
measured. The coordinator's version check compares version strings, so two
builds with the same number and different code look the same to it. The largest
collection served on one machine is still 124 427 347 molecules.

## 0.23.0 — 2026-09-11

**No rebuild. A database can now grow and shrink without being rebuilt, and one
field on the wire changes what it counts.**

**Adding to a database without rebuilding it.** `moleculo index append <db>
<input.smi>` turns the new molecules into one more shard and touches nothing
already there. The result is the index a full rebuild of both inputs would
have written — **byte for byte, all ten files of every shard**, measured on the
first 200 000 lines of ChEMBL cut in two — and existing row identifiers do not
move. A database built as a single shard, which is the default, is converted by
**hard-linking** its files into the several-shard layout rather than copying
them, and swapped in with one rename.

**Deleting rows.** `moleculo index delete <db> --id ID` or `--ids-file FILE`
names molecules by the identifier in your input, never by row id — a row id
means something only until the next rebuild. A deleted row is gone from every
answer: over the first 200 000 lines of ChEMBL — 199 997 molecules — with 10 001
deleted, the database answers
**56 of 56 corpus queries identically to the same corpus rebuilt without them,
in every field**. An identifier that matches nothing is named in the output. ⚠
**Deletion frees no disk space until a rebuild**, and `index inspect` now shows
the built count beside the live one so you can see what a rebuild would reclaim.

⚠ **`recordsTotal` now counts the rows a client can still retrieve**, not the
rows the index was built from. On a database with nothing deleted — every
database before this release — the two are the same number and nothing you see
changes. It has to count live rows: a similarity search promises that
`recordsFiltered` equals `recordsTotal` and that the histogram sums to it, and
counting built rows would break both at once on the first deletion.

**Fixed, and it was in every earlier release: a repeated search after a reload
answered from the collection that was there before.** A database that gained a
shard and was reloaded kept answering an *identical* request with the old count
— 83 710 hits over 100 486 rows, beside a `recordsTotal` of 199 997 in the same
response — while any other query saw the whole database. The result cache was
keyed by the database's name, and the name is what did not change; it is keyed
by what the database holds now. Nobody had seen it because nothing had ever
changed a database under a running server before `--build-dir` and reload made
it routine.

⚠ **Neither command has an HTTP route, deliberately.** The server has no
authentication, and a destructive route in front of it would be a delete button
for anyone who can reach the port. Both run on the machine that holds the index,
and a running server sees the change at its next reload — pass `--notify` to
ask for one.

**What is not known.** The deletion check runs on every row of every scan; with
nothing deleted it costs a bounds check, and its cost with a full bitmap on a
billion-row shard has not been measured. On a 7 420-molecule benchmark the
difference was below what this laptop can resolve, which is no measurement, not
no cost.

## 0.22.1 — 2026-09-09

**No rebuild; only `fmt=sdf` output changes.**

**`fmt=sdf` states the stereochemistry it used to lose on sulfoxides,
bridgehead nitrogens and fused cyclopropanes.** Over the five populations the
README names, the records that stated *less* stereochemistry than the source
go from **134 to 8** of 76 094, with 0 stating anything false before and after.
Two mechanisms, both the writer's: a three-coordinate centre with a lone pair
— `[S@](=O)`, `[S@+]`, a nitrogen at a bridgehead — was never marked, because
the wedge chooser wanted four drawn directions and a lone pair is not drawn
(78 descriptors); and a three-membered ring fused on another was built with
its apex on the ring atom it was fused to whenever the shared bond wrapped the
ring's order (46). The second also changes drawings that carried no
stereochemistry: about 6.5 % of ChEMBL records draw differently, and records
with two atoms at one point fall from 21 % to 16 % of ChEMBL — ⚠ which says
the layout is legible, not pretty, and that figure is new and not a promise.
The 8 that remain are bridged cages and one crowded peptide.

## 0.22.0 — 2026-09-07

**No rebuild. A database can now be served from more than one machine, and the
warning about who may reach a server grows a second paragraph.**

**A database on more than one machine.** A collection that does not fit one
box is served as *parts*: every part is an ordinary `moleculo serve` holding
some of the shards, and a coordinator — the same binary, holding nothing of
its own — names them and answers as if it held everything. Name them on the
command line, `--part big=one@http://one:8080 --part big=two@http://two:8080`,
in shard order, or in `<root>/big/parts.json`; a flag wins over the file, and
a database is local *or* parts — both at once is refused at startup with the
name. The coordinator forwards every request to every part over the same
protocol you use, and merges: hits in the order one server would return them,
counts summed, a similarity re-ranked by score, `partStats` keyed by part
instead of by shard. A page across the seam between two parts costs each part
one request. Warming, evicting, uploading and reloading are done on the part
that holds the disk.

⚠ **One thing a coordinator answers differently, and it is declared rather
than hidden:** a similarity's ties. The wire carries a score to three decimals
and one server ranks by the exact one, so among rows a coordinator cannot tell
apart it orders by row index — 22 rows in seven ties of a `length=100` ranking
on world-drugs, swapped inside their tie and nowhere else, and a page that
ends inside a tie can show different members of it. The set inside a tie, the
scores and the histogram are identical.

**When a part does not answer** the database is *incomplete* in the same shape
a missing shard makes it: the warning names the part and the reason, the count
is a floor, `verified` is how many rows the answering parts looked at. ⚠ That
last number read **0** in the first build of this release — the test had asked
only whether the field existed, and the release check read it — so the figure
is now asserted, not its presence. The same check found an identity reply
carrying `"warning": null` where one server omits the field; it is omitted now. A similarity over a partial
collection is refused with `503` and a negated search with `400`, because a
ranking over some of the rows is not a ranking and the complement of a floor is
wrong permanently. `/dt/data` lists the parts without asking them — the first
version asked, and a coordinator hung on its own parts for it.

⚠ **THE PARTS MUST BE REACHABLE ONLY FROM THE COORDINATOR.** A part is a full
server with the same unauthenticated surface; query strings travel to it over
plain HTTP. The README says this in capitals and the coordinator prints it at
startup. Two lines of this README that said the software sends nothing anywhere
now say *except to the parts it was told to serve*.

⚠ **Demonstrated, not measured.** The test holds four servers in one process —
two parts, one server holding both their shards, one coordinator — to identical
answers on every corpus query, a page across the seam, a similarity, an
identity and all three text formats, then stops a part and checks the degraded
answers. Nobody has run it across two machines and there is no throughput
figure for doing so. **Shard order across parts is your promise, not a check**:
the wire carries a row's index within its shard and never the shard, so a
coordinator given the parts out of order returns hits out of order and cannot
know.

New in the binary: `ureq` 3 as the HTTP client, without TLS on purpose —
a part is inside your perimeter by contract. Connect timeout 5 s, a whole
exchange bounded by the search's deadline plus 5 s, response bodies capped at
256 MB.

**What has not changed.** Every hit set, identity key, aromatic perception and
ring set is byte-identical to 0.21.0; the index format is unchanged at version
3 and nothing needs rebuilding.

## 0.21.0 — 2026-09-07

**No rebuild. The identity key stopped hearing a slash that cannot mean
anything, one limitation in this README was eleven releases stale, and two more
questions with no oracle read zero at scale.**

**A directional mark that cannot carry a configuration no longer moves the
identity key.** `/dt/{db}/identity` answers from a key computed over the
molecule, and until now a `/` or `\` on a double bond went into it whatever the
bond could actually mean. Two places a mark means nothing: a double bond inside
a ring of fewer than eight atoms, whose geometry the ring forces; and a double
bond one of whose ends carries two substituents that are the same to chemistry
— `C/C=C(/C)C`, or a nitronate `C=[N+]([O-])[O-]` — where *cis to which one*
has no answer. `RDKit` assigns no stereo to either and its writer still emits
marks on them in a random walk, which is how one molecule of 40 000 at 25
spellings came back with two keys: a cyclohexenyl nitronate, 23 spellings one
key and the marked spelling another. The key now ignores both, by `RDKit`'s own
two rules, and the symmetry test uses the equitable refinement rather than the
canonical rank — the rank's ties have been broken so that a string can be
written, and it tells two methyls apart. ⚠ **Keys are not stored in the
index**, so nothing needs rebuilding. Measured: **0 keys moved on all 2 897 819
ChEMBL rows** (ChEMBL writes no such marks) and **0 of 40 000** unstable at 25
spellings after. A mark that does mean something still counts: cyclooctene
keeps its trans, and methyl-against-ethyl keeps its side.

⚠ **Two limitations in this README were stale, one for eleven releases.** *A
hydrogen on a charged sulfur is dropped from an SD file* had been fixed by
0.9.0's valence field and stood as live since; it is struck through with the
reason. *One molecule in 78 935 leaves `fmt=sdf` as a different isomer* was
measured over two ChEMBL samples nobody recorded how to draw; over five
populations anyone can rebuild it is **0 of 76 094**, and the entry now says
that the one — a fused macrolactam — is a real class whose rate is not known.
Both found by re-deriving every figure whose population was never written
down, which is the pass that found the bare-metal defect in 0.20.1.

**Two more zeros, at the scale they are about**, with the instruments
committed: the parallel scan returns the serial scan's answer on **56 of 56**
corpus queries over an 8 476 919-row PubChem shard — hits, rows verified and
rows undecided — where the test had only ever said so on 3 004 rows; and
`/dt/{db}/identity` finds **1 001 of 1 001** sampled rows of a 2.9 M ChEMBL
shard through the served endpoint, every answer complete. ⚠ A zero is a
statement about the population it was read on, and both are named.

**Unchanged:** no format bump, no vocabulary change, no change to any hit set,
aromatic perception or SD output.

## 0.20.1 — 2026-09-06

**No rebuild. One fix to the SD file writer, and an instruction if you exported
bare metals.**

**A bare metal came back from an SD file as its hydride.** `[Na]`, `[Li]`,
`[Cs]`, `[Ra]` — any atom outside the organic subset with no bonds and no
hydrogens — has a total valence of zero, and the writer put `0` in the atom
line's valence field. In V2000 a written zero means *not stated*, so a reader
derives the valence itself; RDKit's default table says sodium takes one bond,
radium two, and a lithium citrate written as three lithium atoms came back as
three lithium hydrides. **Three records in a 100 000-line ChEMBL prefix, each a
different compound on the way back.** V2000's code for zero valence is **15**,
and it is written now for every such atom, charged or not. Measured after the
fix over six populations — world-drugs, real-space, mcule, two 100 000-line
ChEMBL prefixes and the PubChem 100 000 sample — **0 records return as a
different graph**, and nothing else in the SD output moved.

⚠ **If your collection holds bare metals and you exported SD files with 0.20.0
or earlier, export them again.** Search was never affected: the molecule stored
and matched is correct, and so is every other output format.

⚠ **How it was found, because the method is the point.** The README's
"structures that come back as a different molecule are now 0 in 100 000" was
measured on a PubChem sample that holds no bare metal, and had stood for three
releases. Re-deriving a *different* row of the quality ledger — one whose
population nobody had recorded how to draw — over named ChEMBL prefixes turned
the three up as a bucket the diff tool already had and nothing had ever filled.

**Unchanged:** no format bump, no vocabulary change, no rebuild, no change to
any search or to the SMILES, TSV or CSV outputs.

## 0.20.0 — 2026-09-04

**No rebuild. Nothing about your index or your answers changes — this release is
speed, and two things learned about the product that the README now says.**
Every hit set, identity key, aromatic perception and ring set is byte-identical
to 0.19.0, asserted by the goldens and by two population comparisons rather than
believed.

**A substructure scan is a fifth faster, a ring query a quarter, and a scan on
four threads nearly a third.** Three changes, each measured against the commit
before it in four alternating rounds on one machine — the only comparison this
project accepts — and compounded here, because an absolute millisecond on this
laptop is not a number that travels:

| | change 1 | change 2 | change 3 | together |
|---|---:|---:|---:|---:|
| benzene over 7 420 molecules | — | −6.1% | −13.6% | **≈ −19%** |
| an ester query | — | −5.6% | −15.5% | **≈ −20%** |
| `[R2]`, which forces full ring perception | −23.0% | — | −3.5% | **≈ −26%** |
| benzene on four threads | — | −18.1% | −15.1% | **≈ −30%** |
| decoding alone, no matching | — | — | — | unmoved, as the control |

A dash is a verdict withheld: the change was smaller than that benchmark's own
spread. Similarity and screening are unchanged; nothing on those paths was
touched.

**What was actually done**, in three steps, each predicted before it was run:

- **A benzene scan allocates nothing per row.** It allocated 5.8 times per row
  and every one was scratch the next row needed again at the same size: the
  adjacency index a reused molecule rebuilt from nothing, the valence array of
  the hydrogen pass, the matcher's two search buffers. All three are kept now.
  ⚠ The parallel scans gained two to three times what the serial ones did —
  eight workers freeing the same three buffers per row made the allocator a
  shared cost no single-threaded profile could show.
- **The hydrogen pass runs only when the query reads a count.** Filling in the
  hydrogens a record does not store is a sweep over every bond of every row,
  and `c1ccccc1` never reads one. The scan now asks the query first; `H`, `X`,
  `v`, an enforced stereo check, a recursive subpattern and a formula still
  fill. This replaced the alternative of storing the counts in the index, which
  would have cost every operator a rebuild for the same gain.
- **Ring perception walks ring bonds only, and keeps its candidates in two
  arenas.** The shortest-cycle search was exploring every substituent of a
  drug-like molecule before finding its way round the ring, and allocating a
  pair of vectors per ring bond to hold what it found.

**Two things the README now says that it did not, both measured this week:**

- ⚠ **The screening index plans one corpus query in fifty-six on a real
  PubChem shard**, against four in fifty-six on the 200 000-row prefix it was
  judged on. Every hit set is still identical to the scan's; the features the
  other three need are simply above the density ceiling on the real
  collection. How much your index screens is a property of your collection,
  and the README says so where the four-in-fifty-six figure used to stand
  alone.
- ⚠ **The minimal ring basis costs something on ordinary chemistry**, not only
  on fullerenes: about one PubChem molecule in a hundred has a ring set that
  depends on how it was written, and on those `[R3]` — an atom in three rings
  — answers by the spelling the collection stored, on about 0.12% of
  molecules. `[R2]`, `[r5]` and `[r6]` never do. The ruling to keep the minimal
  basis stands; the README's limitation now carries this price beside the
  fullerene one.

**Unchanged:** no format bump, no vocabulary change, no rebuild. Every
limitation in the README stands where 0.19.0 left it, plus the one above.

## 0.19.0 — 2026-09-03

⚠ **Rebuild your indexes when convenient; nothing forces it.** The format is
unchanged at version 3 and every existing index opens and answers. Three things
in this release change what is *stored* — which molecules the parser accepts,
which bonds are aromatic, and which rings a cage has — and an index built
earlier keeps the old answer on exactly those rows. Measured, the rows are few:
**1 in 2 897 819** of ChEMBL reads differently, **39 in 9 999 789** of PubChem,
plus **10 in 500 000** whose rings change without their counts changing, and a
handful of molecules per million that older readers refused outright and are
therefore absent from an older shard.

**The reader stopped consulting the perceiver.** A valid SMILES that RDKit's own
writer produces — `c1ccccc#1`, `c1cc[siH]cc1`, `c1cc[n+](-[b-]2ccc3ccccc3c2)cc1`
— came back as a `400`, because the table that turns a lower-case string into
alternating bonds had no entry for an atom this build would never itself call
aromatic. Reading a string and deciding what it means are different jobs. Three
entries and one element symbol, every cell run against RDKit: a triple bond
fixes an atom exactly as a double one does, silicon shares carbon's rule, `[b-]`
is isoelectronic with carbon. ⚠ **The chemistry did not change** — those rings
still read as *not* aromatic, which is what Arthor answers; RDKit alone calls
them aromatic. **6 of 499 971** PubChem molecules refused in one spelling and
accepted in another are now **0**; ChEMBL's four aromatic-boron refusals read;
and a triple bond inside a thiophene, which the README had defended refusing,
reads too, as it does in Arthor. **On ChEMBL, the molecules this build refuses
are now exactly the ones RDKit refuses.**

**Five ring-fusion bonds read single where both references read aromatic.** In
a fused system where two rings fail the aromaticity test alone and a third
passes, the combination that puts their shared bond on an aromatic circuit was
never examined, because every ring in it was already settled by another. A
settled ring is not a marked bond. ⚠ **The same skip had made those five
molecules' identity keys depend on how they were spelled** — two keys each,
now one. The four fusion bonds that remain all sit in one tetra-azo molecule
where Arthor reads every bond as this build does.

**The ring basis held things that were not rings.** The fallback that finds
rings in bridged cages dropped the first atom of its walk, and nothing checked
that the last atom was bonded to the first — so a five-ring missing one atom
was stored as a four-ring, and it displaced a real ring. **A `[r3]` query used to
match a pentaprismane, which has no three-ring.** Ten molecules in 500 000 held
such a ring; every one is a cage or a bridged polycyclic. One fullerene adduct
that read one aromatic atom fewer than both references reads correctly now;
three strapped porphyrins read as Arthor reads them where RDKit gives seven
different answers depending on spelling. ⚠ Ring *counts* moved nowhere — this
was always the right number of rings, one of them wrong.

**A ruling recorded, not a change.** The owner has decided to keep the minimal
ring basis rather than adopt every relevant cycle. What that keeps: every `R`
and `r` ring primitive answers as it does today on the 1.39% of PubChem where
the two definitions disagree. What it costs, now stated in the README as a
declared limitation rather than an open question: on fullerene cages the ring
choice follows the spelling on 21 of 22, `identity` is unreliable there as a
class, and one fullerene adduct reads 65 aromatic atoms where both references
read 66.

⚠ **Three numbers in the README were wrong and are corrected, each with the
reason.** *Refused where RDKit accepts: 5* was measured on a corpus that had
been recovered from a shard and so could not hold a refusal at all. *455 of
497 693 undecidable rows* was a sample nobody recorded, 150× out; the figure is
30 of 9 999 789. *84.3 bytes per molecule* for the 124 M index was a number no
other document carried; it is 92.5, built by 0.17.0.

**Unchanged:** no format bump, no vocabulary change (the instance was asked:
`CINQRS`, no gaps, and the collision on `G` that the 2026-08-25 sweep found is gone — the instance no longer accepts it). Speed is
untouched. Every limitation in the README stands where 0.18.0 left it except
the three closed above.

## 0.18.0 — 2026-09-01

**No rebuild. Nothing about your index or your answers changes — this release is
speed.** After two versions that asked for a rebuild, this one asks for nothing:
every hit set, identity key, aromatic perception and molfile signature is
byte-identical to 0.17.0, and that is asserted by tests rather than believed.

**A substructure search is 17–23% faster, and decoding is 26% faster.** Measured
against 0.17.0 on the same machine in one sitting, four alternating rounds:

| | 0.17.0 | 0.18.0 |
|---|---:|---:|
| benzene over 7 420 molecules | 16.4 ms | **12.7** |
| an ester query | 13.8 | **11.3** |
| `[R2]`, which forces full ring perception | 61.8 | **50.9** |
| the same on two threads | 10.3 | **8.2** |
| decoding alone, no matching | 7.2 | **5.3** |

Similarity and screening are unchanged, because nothing on those paths was
touched.

**What was actually wrong.** Three things, each an allocation nobody had looked
for, found by profiling rather than by reading:

- the matcher allocated a vector **on every node of every search of every row**,
  to hold the candidates it was about to loop over;
- decoding a molecule built its **entire adjacency index** — three allocations —
  to compute hydrogen counts, a question that is one pass over the bonds, and it
  did that before anything had asked whether the row was even a candidate;
- ring perception allocated three vectors **per ring bond**, where one set per
  molecule does.

⚠ **The honest shape of it**: a profiler said the allocator was 40.7% of a ring
query's time, and the first two readings of *which* allocation mattered were
wrong while being right that allocation did. What worked was reading the call
path rather than the largest-looking data structure.

**Unchanged:** no format bump, no vocabulary change, and every limitation in this
README stands where 0.17.0 left it — the fullerene identity limitation, the 202
documented aromatic divergences, the rows too branched to decide, and the six
molecules per 500 000 still refused in one spelling and accepted in another.

## 0.17.0 — 2026-08-31

⚠ **Rebuild your indexes when convenient.** The format is unchanged at version 3
and every existing index opens and answers. This release makes the parser accept
molecules it used to refuse, and a molecule refused at build time is not in the
shard at all — so if your collection writes those structures in the aromatic
form, an older index is **missing** those rows from every answer and no query can
reach them.

⚠ **On PubChem that is zero rows, and the number is here because it was measured
rather than predicted.** All 124 427 347 molecules were rebuilt at 0.17.0 and the
count came back **exactly the same**: PubChem writes these structures Kekulé
(`C1=CC=[C-]C=C1`), which every earlier version already read. The rows this
release adds are the ones a collection writes *aromatic*. What a rebuild buys
every collection is the corrected perception and 0.16.0's working screen — and
⚠ **it costs 7.1% more index**, 86.37 → 92.54 bytes per molecule on that build,
all of it in the screening slice, which is what 0.16.0's fix indexes twice.

**A molecule is no longer accepted or refused depending on how it was drawn.**
An aryl carbanion — a phenyl anion, a Grignard, an aryllithium — is written
`C1=CC=[C-]C=C1` by PubChem, which we read, and `[c-]1ccccc1` by RDKit, which we
answered with a `400`. One structure, two answers, decided by the notation. Over
the first 500 000 lines of PubChem at six spellings each, **45 molecules were
split that way; 6 remain**, and those six are three different things: an aromatic
ring holding a triple bond, aromatic silicon, and an aromatic borate.

⚠ **The rule, for anyone who needs to predict it.** A charged aromatic carbon
donates its lone pair to the ring — and so takes no double bond — only when it
carries a hydrogen or a third substituent, which is cyclopentadienyl and
tropylium. With two ring bonds and no hydrogen the charge sits in the orbital the
missing hydrogen left, the ring keeps its six π electrons, and the atom still
needs a double bond. Read the other way it left five carbons needing one, an odd
number, and the molecule could not be kekulized at all.

**Nothing else moved, and that was measured rather than assumed.** Identity keys
over the three reference corpora — 22 423 molecules — are unchanged, and so are
the keys of all 67 ChEMBL molecules that hold a charged aromatic carbon. The rule
is consulted only for aromatic atoms and differs only for a charged carbon, so a
molecule without one is bit-identical. The whole decision boundary was checked
against RDKit 2026.03.5: thirteen cases, thirteen agreements, including the five
it refuses where we refuse too.

⚠ **A claim in this README has been corrected rather than quietly dropped.** It
said "40 in 100 000 are refused in one spelling and accepted in another". A
measurement on a named population first read **zero** — and that zero was wrong,
because every spelling in it was generated by RDKit and therefore aromatic, so
the Kekulé form that disagrees was never in the sample. With the collection's own
string included it reads 10 in 100 000, and the original claim was right in
substance all along.

**Unchanged:** no format bump; hit sets, counts and every search type answer as
they did; the 202 documented aromatic divergences, the fullerene identity
limitation and the rows too branched to decide are all where 0.16.0 left them.

## 0.16.0 — 2026-08-30

⚠ **Rebuild your indexes when convenient — nothing breaks if you do not.** The
format is unchanged at version 3 and every existing index opens, searches and
answers correctly. What changed is that a substructure search can now **reject
rows before decoding them**, and the shard has to have been built by this
version for it to happen: what the stored feature strings mean changed, the
shard records which meaning it was built with, and a planner that does not
recognise it declines rather than guessing. An older index only scans.

**A substructure search skips rows it can prove cannot match.** Every shard
already carried an index of the features its molecules hold; until this release
the planner could not build a plan from an ordinary query, so nothing was ever
skipped and every row was decoded and matched. Measured over 199 977 rows and
the 56 corpus queries, with every hit set asserted identical either way: four
queries get a plan and all four win — `S(=O)(=O)N` reads **3 801 candidates for
3 712 real hits**, `FC(F)F` 4 673 for 3 904, `c1cn[nH]c1` 3 264 for 405, and
`c-c` is exact at 10 724.

⚠ **Two defects, one on top of the other, and the second was only reachable once
the first was fixed.** A requirement needed a *concrete bond*, and every bond an
ordinary SMILES query writes is implicit — so `S(=O)(=O)N` could name no feature
at all and the planner returned nothing on **56 of 56** corpus queries, for the
life of the project. The first plan it built then dropped **17 real hits of
3 712**, because formal charge was in a molecule's stored feature while no query
can ask about a charge: every sulfonamide spelled `[N-]` was invisible. Charge is
gone from the vocabulary — the knob that carried it was deleted rather than
defaulted off, because a setting with an unsound position should not exist.

⚠ **What still scans, and it is not a budget question.** The other 52 corpus
queries are refused a plan and that is correct: most are bracket SMARTS the
planner cannot read, and they name things too common to be worth skipping. **A
fused ring is unscreenable by construction** — naphthalene's short paths are the
same runs of aromatic carbon as benzene's — so `c1ccc2ccccc2c1` scans however
your index was built.

**An abandoned search is no longer reported as an absent match.** The matcher
abandons a molecule after a step budget, correctly, since an index build must not
hang on one row. Two paths still folded *we gave up* into *there is nothing
here*:

- **A highlight.** A hit with no highlight meant both *we looked and there is
  nothing to draw* and *we ran out of steps*. The rows were always hits and still
  are; the answer's `warning` now says, in its own sentence, how many hits on the
  page have no highlight because the search hit its budget. The `highlights`
  array keeps exactly the shape it had.
- ⚠ **The identity key, which is the one that could return a wrong answer.**
  `/dt/{db}/identity` standardises a molecule by searching for the patterns of
  the rules that might apply. A search that was abandoned came back
  indistinguishable from a rule that does not apply, so the rule was skipped and
  the molecule keyed as though it had been checked — and a quietly different key
  answers *"we do not hold this"* about a compound the collection holds.
  Standardisation now **refuses** that molecule instead, naming what it could not
  decide.

⚠ **This has never fired on any collection we can build, and that is said rather
than glossed.** Instrumented over `world-drugs`, `mcule`, `real-space` and
500 000 PubChem molecules: **42 million searches, zero abandoned**, the deepest
1 332 steps against a budget of 1 000 000. It is fixed because the class of
answer was wrong, not because anyone saw a wrong key. Control: 122 423 molecules
re-keyed either side of the change, **not one key moved**.

**The identity limitation on fullerenes is now stated with its price.** The
README said the key moves for "2 in 40 000" molecules, which reads as rare and
nearly fixed. That is how often a fullerene lands in a random forty thousand, not
how often the defect fires: on the population it is about — 22 bare carbon cages
at 24 spellings each — **21 of 22 give more than one key** and one gives
thirteen. If your collection is fullerene chemistry, treat `/dt/{db}/identity` as
unavailable rather than rare. The alternative is now measured too: the ring
*count* on a fused cage is stable, the *choice* of rings is not, and adopting the
stable definition would change the ring count on **1.39% of PubChem** and with it
every answer built on ring perception. That is a decision nobody has taken, so
the limitation stands.

**Unchanged and still true.** No index format bump. Hit sets, counts and every
search type answer exactly as they did — the only search-visible additions are
the new warning sentence and the standardisation refusal that has never
triggered. The 202 documented aromatic divergences, the 40 in 100 000 spellings
refused where another spelling is accepted, and the rows too branched to decide
are all where 0.15.0 left them.

## 0.15.0 — 2026-08-30

⚠ **Rebuild your indexes when convenient — nothing breaks if you do not.**
The format is unchanged at version 3 and every existing index opens and answers.
But this release changes which bonds are perceived aromatic, and an index stores
that perception rather than recomputing it, so a shard built before 0.15.0 keeps
the older answer on **about one row in five thousand five hundred**. Measured
over 500 000 PubChem molecules: 90 rows differ, on 144 bond flags, and **not one
atom flag**. Only a query that asks about bond aromaticity can tell.

**A fused ring system marks its aromatic bonds the way the reference does.**

Aromaticity in a system of several fused rings is decided over *combinations* of
those rings, and a bond that lies inside one aromatic combination can lie on the
edge of another. This build used to decide once, from the first pair it found,
and never revisit — so such a bond was recorded as not aromatic even when a
second combination put it on a genuine circuit.

Measured against RDKit over 398 040 ring-fusion bonds in 500 000 molecules,
disagreements in the affected class go from **145 to 9**. Over the 1 527
molecules that hold such a bond, full agreement goes from 1 459 to **1 521**.
Nothing else moved: the documented macrocyclic divergences stay at 185, three
committed corpora stay at 100.000%, the SMILES round trip over 500 000 molecules
is still exact, and 168 corpus-query hit sets are byte-identical.

⚠ **Aromatic *atoms* did not change**, here or anywhere in that measurement. If
you have been reading atom aromaticity, this release is invisible to you.

**A formula query can now find a molecule with a wildcard atom in it.**

A wildcard — `*` in SMILES, the atom that stands for anything — was dropped from
the formula this build writes and refused in the formula it reads. So
`*C(=O)Nc1ccccc1` was described as `C7H6NO`, which is a formula for a different
molecule, and no formula query could reach that row, not even one written from
the row itself. The formula now carries it, `C7H6*NO`, in the position RDKit
uses; `*3` asks for exactly three wildcard atoms, the same way `C3` asks for
exactly three carbons.

⚠ **If your collections are ordinary molecule files this changes nothing** —
there is not one wildcard atom in any corpus this project measures against. It
matters for Markush structures and R-group catalogues.

**What still does not work.**

- The two fullerene cages whose identity key depends on how they were written
  are still there, and on fullerene chemistry generally the endpoint remains
  unreliable — 21 of 22 bare carbon cages give more than one key.
- Nine ring-fusion bonds in 398 040 still disagree with RDKit, down from 145.
- Everything the 0.14.2 notes list as outstanding is still outstanding.

## 0.14.2 — 2026-08-29

✅ **No index needs rebuilding**, and nothing about how a molecule is stored or
searched moved. This release is about answers the previous ones gave that they
should not have given.

⚠ **One thing that used to answer now refuses.** If you negate a search — `qopts=N`
— over a collection holding a row the matcher could not decide, you get an error
instead of a result. That is deliberate, and the paragraph below says why.

**A negated search no longer hands back rows it cannot vouch for.**

The matcher abandons a molecule that is too branched to decide inside its work
budget, and reports those rows apart, as `undecided`. But a negated search asks
for the *complement* — the rows your query does **not** occur in — and an
undecided row was being counted as a non-match, so it was returned to you as a
row your query is absent from. It might well contain it; nobody looked.

That is a wrong row in your results, not a missing one, which is why the answer
is now a refusal naming how many rows it could not decide. ⚠ **Raising the work
budget is not offered as the fix** — it trades a silent wrong answer for a slow
one, and the bound is what stops an index build hanging on a single molecule. Run
the search without `qopts=N`: the positive answer reports the same rows as
`undecided` rather than guessing about them.

**`identity` no longer says its answer is complete when it is not.**

`/dt/{db}/identity` answers *do you already hold this compound*. If a candidate
row could not be decided, its key was never computed and it could never appear in
`matches` — and the response still said `"complete": true`. It now says `false`,
which is the difference between *we looked and it is not here* and *we could not
finish looking*.

**And the tautomer count in `explain` no longer claims to be complete when a rule
was abandoned.**

`explain.tautomerFormsComplete` was set `false` only when the form limit was
reached. A rule whose search ran out of budget, or hit the per-rule match cap,
left the field saying `true` over an enumeration that had been cut off. A field
named *complete* is the worst place for that.

**What did not change.**

- No format bump, no migration, no rebuild.
- Hit sets, counts and rendering are all unmoved for every search that did not
  involve an undecided row — which, measured, is essentially all of them: 30
  rows in ten million cannot decide *themselves*, the easiest query there is.

## 0.14.1 — 2026-08-28

✅ **No index needs rebuilding.** The format is unchanged at version 3. An index
built by any earlier version opens, and this release does not change a single
byte of one — that was measured on 21 923 molecules, file by file, not argued.

⚠ **If you hold SDF files from 0.14.0 or earlier, export them again.** This is
the third correction in two releases to what a reader takes out of an SDF record,
and the largest.

**An SDF record no longer claims unpaired electrons an atom does not have.**

This build expected a negatively charged phosphorus, sulfur or iodine to reach a
*higher* valence than it actually does, and wrote the shortfall down as a
radical. The consequence: **every iodide counter-ion this project has ever
exported carried a triplet radical — 1 189 records in 100 000.** A reader is told
those atoms have unpaired electrons. They do not.

Measured atom for atom against RDKit over 100 000 PubChem molecules: records
making a claim no atom supports go from **1 189 to 0**, agreement from 98 239 to
**99 386**, and nothing that was right became wrong.

⚠ **Nothing could see this until something looked for it.** The check this
project runs on SDF output compares the molecule a reader gets back, and RDKit
renders an iodide with unpaired electrons to exactly the same string as one
without. The defect was invisible to every measurement taken here until a
per-atom comparison was written.

**And the last three structures that came back as a different molecule are
fixed.** They were the phosphide anion `PH2-`, the same expectation seen from the
other side. **Structures that come back as a different molecule are now 0 in
100 000**, down from 15 before 0.14.0.

**What still does not work.**

- **`F[Kr]F` cannot be read back by RDKit.** We write it correctly; its valence
  model declines krypton difluoride.
- **Radical state on a metal is not modelled here at all.** 601 records in
  100 000 state fewer unpaired electrons than RDKit does, every one of them on an
  atom outside the organic subset. That is a gap, not a wrong answer.
- Everything the 0.14.0 notes list as outstanding is still outstanding.

## 0.14.0 — 2026-08-28

✅ **No index needs rebuilding.** The format is unchanged at version 3, and
nothing about how a molecule is *stored* or *searched* moved in this release.

⚠ **If you have SDF files exported by an earlier version, export them again.**
Two things an SDF record used to say were not in your input, and both are fixed.
The coordinates are the same; what changed is what a reader takes from them.

**An SDF record no longer claims a double-bond geometry you did not state.**

A molfile has no way to shrug in its coordinates: a reader works out cis or trans
from where the atoms sit, so the drawing answered a question nobody asked. Over
100 000 PubChem molecules, **9 751 records came back through RDKit carrying a
descriptor their input never wrote** — nearly one in ten. The format does have a
way to say "either" — the crossed double bond — and it is now written wherever
the structure leaves the geometry open, matching RDKit bond for bond. That count
is **0**, and agreement on molecules with stereochemistry goes from 93.3% to
**99.8%**.

⚠ This mattered more than its size because `fmt=sdf` is what this README
recommends for round-tripping results through another toolkit, *precisely
because* `fmt=smiles` has a portability problem. The escape hatch was the leakier
of the two.

**An SDF record now states the valence of an atom a reader cannot guess.**

Fifteen molecules in 100 000 came back as a *different molecule* because the
total valence was never written down, so the reader applied its own default —
and the default was wrong in both directions. `C[SnH3]` came back with one
hydrogen instead of three; `[Te][Te]` came back with one hydrogen each where it
had none. Tin, thallium, tellurium, silicon, manganese, arsenic and iridium.
**Twelve of the fifteen now round-trip.**

Carbon, nitrogen and oxygen were never affected — a reader reconstructs those
correctly, which is why ordinary organic chemistry has always been fine here and
why this took thirteen releases to surface.

**What still does not work, and one correction.**

⚠ **The README used to say `fmt=sdf` "does not have this problem".** It had two.
That line is corrected rather than quietly rewritten.

- **Three molecules in 100 000 still come back different**, all of them the
  phosphide anion `[PH2-]`. The cause is not the writer: this build expects four
  hydrogens on a negatively charged phosphorus where RDKit expects two, so the
  two it has are reported as unpaired electrons. Fixing that changes how every
  charged atom is *read*, not how it is written, so it is tracked separately.
- **`F[Kr]F` cannot be read back by RDKit.** We write it correctly; its valence
  model declines krypton difluoride.
- Everything the 0.13.0 notes list as outstanding is still outstanding, including
  the two fullerene cages whose identity key moves with the spelling.

## 0.13.0 — 2026-08-28

✅ **No index needs rebuilding.** The format is unchanged at version 3.

⚠⚠ **Every identity key changes value.** Nothing stores one — identity is
computed from the index you already have, which is why no rebuild is needed — but
**if you cached keys of your own, recompute them.** A cached key from 0.12.0 will
not match a fresh one, and nothing will tell you.

**A query drawn from a molecule finds it, whichever way either was written**

Three fixes to the same underlying thing: whether the answer depends on how the
SMILES was *typed* rather than on what the molecule *is*.

⚠ **The identity key was reading a coin-toss.** When a ring is aromatic the key
ignores which way the alternating single/double assignment landed, because that
is a choice with no chemistry in it. The test for "is this a free choice" was too
narrow — it asked whether the *bond* was flagged aromatic, when the question is
whether both its *atoms* are. One molecule in eighty-three spellings changed key
on nothing but where a double bond happened to fall.

⚠ **A stereocentre's parity was fitted to how a corpus writes molecules.** The
rule that decides when a three-coordinate sulfur, phosphorus or nitrogen reads as
its own mirror image was derived twice, both times on molecules as their corpus
wrote them — and re-spelling the same molecules broke thirteen sulfur centres
that had been correct. The rule now asks the *molecule* (does this centre carry a
double bond?) instead of the *string* (is there an `=` after the ring digit?),
which turns out to be the same question with a spelling-proof answer.

Together: **the same compound spelled two ways gave two identity keys 17 times in
100 000, and now does so 2 times in 40 000** — see the corrected limitation below.

**Structures we write are more portable**

A ring-fusion bond inside a fused system was marked aromatic when the circuit
that made the system aromatic does not run through it. Both RDKit and Arthor mark
that bond single, and the disagreement made our written SMILES read back as a
different molecule. Over a 497 877-molecule sample, structures another toolkit
misreads go from **22 to 10**.

### Two corrections to what 0.11.0 and 0.12.0 published

⚠ **"The identity key is not invariant … 17 times in 100 000."** Both halves were
wrong. The number came from a check that drew **six** spellings per molecule and
reported a *sampled lower bound* — a figure that cannot be compared between
releases at all, because which molecules surface depends on the draw. Measured
properly, at 24 fixed spellings over 40 000 molecules, it is **2**.

⚠ **"22 of 497 877 written structures are read as a different molecule."** Now
**10**. Twelve were the ring-fusion bond above.

### What is left, and why one half of it is a decision rather than a bug

The two molecules whose key still moves are fullerene cages. On a fused cage the
ring *count* is stable but the *choice* of rings is not — SSSR is famously
non-unique — and this build deliberately takes the cyclomatic number rather than
RDKit's symmetrised SSSR. ⚠ **RDKit symmetrises precisely to make that choice
canonical.** Changing it would change what a ring means everywhere, including
under the aromatic divergences the README lists, so it is a decision to take
rather than a defect to fix.

Unchanged and still declared: **40 in 100 000** molecules are refused in one
spelling and accepted in another; **455 of 497 693** rows cannot be decided
inside the matcher's budget; **one molecule in 78 935** leaves `fmt=sdf` as a
different isomer.

### Inside, where nothing should be visible

Two files were split along the lines of what changes them — rendering an answer
is a different job from deciding it, and counting π electrons is a different job
from perceiving a ring. ⚠ **Two further splits were considered and declined**,
because the sections of an MDL record are that format's own structure and
extracting them would scatter the reasoning that keeps it checkable. Behaviour is
unchanged, and this release's verification was run against that claim rather than
around it.

## 0.12.0 — 2026-08-27

✅ **No index needs rebuilding.** The format is unchanged at version 3.

Three endpoints the reference has and this did not. All three are **off by
default**, each behind its own switch, and everything this server did before is
unchanged.

**Warming an index before you need it** — `--enable-index-control`

The first search against a cold index pays for reading it off disk, which is an
hour at 124 M. `PUT /dt/{db}/data?idxtouch=SUB` (or `SIM`) asks for that in
advance and answers with the database's description, `memInfo` included, so you
can see how much arrived.

⚠ **Warming is advice, not a command.** The kernel may honour it now, later or
never. Measured: on a 2.9 M index the substructure slices went from 0% resident
to 100% in three seconds; on Linux a 64 MB mapping came back at 320 pages of
16 384 within a second, because the readahead is started and not waited for.

⚠ **And it is one of the few things here by which a careless client hurts its
neighbours rather than itself** — warming a 124 M index pulls 10.5 GB into the
page cache and can push everything else on the machine out of it. That is why it
is a switch.

**`idxevict` works on Linux and cannot work on macOS** — and says so

Dropping a file's pages needs `posix_fadvise`, which macOS does not have. ⚠ The
call that looks like it should work returns success and does nothing:

```text
                                   macOS                    Linux
madvise(MADV_DONTNEED)   0, 100% still resident   0, 16384 still resident
posix_fadvise(DONTNEED)  does not exist           0, 16384 -> 0 resident
```

So on macOS the endpoint refuses and explains, rather than answering 200 over a
page cache it did not touch.

**Sending a collection over HTTP** — `--enable-upload`, with `--build-dir`

```sh
curl -X POST --data-binary @catalogue.smi "http://host:8080/dt/upload?name=vendor"
```

⚠ **`"built": false` is in the response and is the part to read.** The file is
stored where a hand-copied one goes; it does not build here, because a 124 M
build is hours and a request that runs for hours looks like a hung server. It
becomes searchable at the next reload, exactly as a copied file does.

⚠ **A name already in use is refused, never replaced.** Uploads are bounded —
2 GB by default, `--max-upload-bytes` to change it, and an oversized body is
refused before it is read into memory. The name is checked against a strict
allow-list because it becomes a filename.

⚠ **There is still no authentication in front of any of this**, which is why
uploading is off unless you switch it on, and why the two settings are refused
as a pair: `--enable-upload` without `--build-dir` will not start.

**A default order for databases** — `--enable-index-control`

`POST /dt/setpriority` takes a JSON array of names and sets the order
`GET /dt/data` lists them in. Names it does not have are ignored rather than
refused, so one stale entry does not fail the request. ⚠ The order is not saved
across a restart — unlike a database's *name*, which stands in every URL, an
ordering that reverts costs a client nothing it cannot see.

### Refused with a reason rather than implemented

`?idxmigrate=`, `?name=` and `?resolver=` on `PUT /dt/{db}/data` answer `400`
and say why. What migrating an index means is undocumented, and a name or
resolver changed at runtime would not survive a restart — a rename that reverts
is worse than no rename.

### Unchanged from 0.11.0

The limitations that release declared all still stand: the identity key is not
yet invariant to how a molecule was written (17 in 100 000), 22 of 497 877
written structures are read by other tools as a different molecule and 12 are
not read at all, and 455 of 497 693 rows cannot be decided inside the matcher's
budget.

## 0.11.0 — 2026-08-27

✅ **No index needs rebuilding.** The format is unchanged at version 3.

⚠⚠ **Three of these change answers you have already been given.** If you have
searched for a deuterated compound, a metal complex, or a molecule with a
sulfoxide in a ring, the result you got was wrong and this release corrects it.

**A query naming an element inside brackets now means that element**

Inside a SMARTS bracket, element symbols and query primitives share one syntax,
and this build resolved every collision toward the primitive. `[2H]` compiled to
*"isotope 2, carrying one hydrogen"* — **with the element dropped entirely** — so
a deuterium, which carries no hydrogens, failed a query drawn from itself, while
the same pattern matched unrelated atoms such as `[NH+]`. Wrong in two
directions from one cause.

Seventeen two-letter symbols went the same way. `[Rh]` was read as *"in a ring,
with one implicit hydrogen"*; `[Rb]` as *"in a ring, and an aromatic boron"*, a
contradiction that matches nothing. ⚠ Eight were misread silently and nine were
refused outright as a `400` — and **the silent eight were the dangerous half**,
because a refusal is visible and a contradiction is not.

Measured over a 497 335-molecule PubChem sample: **3 144 molecules could not be
found by a query written from themselves, and now can.** A further 358 molecules
could not be turned into a query at all and now can.

⚠ `[CH3]` still means *a carbon with three hydrogens*, and `[H1]`, `[!H]`,
`[H;R]` and `[H,C]` still count hydrogens. The rule was read out of the
reference's grammar rather than invented: `H` is the element only when the whole
bracket is *isotope, symbol, charge, label* and nothing else, which is why
`[H+]` is a proton and `[H&+]` is "one hydrogen and a positive charge".

**A sulfoxide in a ring is no longer returned as its mirror image**

A stereocentre written with its ring-closure digit followed by a bond — the shape
a cyclic sulfoxide takes, `[S@]1=O` — had its configuration inverted. ⚠ In the
whole of PubChem the pattern occurs **3 671 times and every one is a sulfoxide**;
all 3 671 were mirrored and now agree with the reference oracle. Round-tripping a
molecule through this build no longer changes 14 stereocentres in 497 877.

**A search now tells you when it could not decide about a row**

Finding whether a query occurs in a molecule is NP-complete, so the matcher gives
up on a molecule after a fixed amount of work rather than hanging your build on
one row. ⚠ **Until now those rows were reported as "your query does not occur
here."** They are now counted apart, in a new `undecided` field, and the warning
says the count is a floor.

For calibration: matching every molecule against **itself** — the easiest query
there is — **455 of 497 693** PubChem molecules exceed the budget. All of them
are symmetric giants: dendrimers, polyfluorinated repeats, cage boranes. ⚠
Raising the budget is deliberately not offered as a fix, because it trades a
silent wrong answer for a slow one.

⚠ The field is omitted when it is zero, so a client written against the
reference API sees exactly the response shape it saw before.

**Concurrent similarity searches now share one pass over the data**

Similarity scores every molecule in the collection, and until now every
concurrent query did that separately. Queries arriving while a pass is running
join the next one, so the server's work per query stops growing with load:
**at ten concurrent queries it was 142 ms each and is now about 60**.

⚠ A single-user server pays nothing for this — one query is 21.5 ms against
21.1 before. ⚠ And a query never joins a pass **already in progress**: it would
receive a score distribution covering part of the collection, which is a wrong
answer rather than a partial one.

### Still true, and now measured more precisely

- ⚠ **The identity key is not yet invariant to how a molecule was written.** The
  same compound spelled two ways gives two keys **17 times in 100 000**, so
  `/dt/{db}/identity` can answer *"we do not hold this"* about a compound the
  collection holds; **40 more in 100 000** are refused in one spelling and
  accepted in another. The three reference corpora read 100.0000% over 179 304
  strings, so it takes awkward chemistry to show. Search is unaffected — no hit
  set depends on the key.
- ⚠ **22 of 497 877 structures we hand back as SMILES are read by other tools as
  a different molecule, and 12 are not read at all.** All are fused ring systems
  where this build marks a ring-fusion bond aromatic and both references mark it
  single. The molecule stored and searched here is correct; the written form is
  not portable. `fmt=sdf` does not have this problem.
- **One molecule in 78 935 still leaves `fmt=sdf` as a different isomer**, and a
  hydrogen on a charged sulfur is still dropped from an SD file. Unchanged.

### A correction to what 0.8.0 and 0.9.0 published

The README told you that if you had concluded a deuterated compound could not be
searched here, *"it could, and it always could."* ⚠ **That was too strong.** The
model always kept the deuterium — nothing was lost reading the SMILES, which is
what that correction was about and it was true — but the **query** side dropped
the element, so searching for one did not work. It works from this release.

## 0.10.0 — 2026-08-26

✅ **No index needs rebuilding.** The format is unchanged at version 3.

⚠⚠ **If you run 0.9.0 or earlier, this fixes something that can break a
database you already have.** Build a sharded database, then run the same command
again — which is what anyone does after a failure, or by habit — and every shard
is refused, correctly, **and the database's manifest is rewritten to say it has
no shards.** The shard directories are all still there; the database simply
stops opening, and the only sign is `every shard is missing or unreadable`.

Reproduced on the released 0.9.0 binary. The manifest is now read from the disk:
it describes the database, not the build that just failed. **If a database of
yours has stopped opening this way, the data is intact** — re-run the build with
`--resume` (the same command, `--shards` and `--generation` included) and it
will repair the manifest without rebuilding anything.

**An interrupted build can be continued**

`--resume` skips a shard already sealed at the destination. A 124 M build is
hours; before this there was no way to continue one, and killing it meant
starting over. A resumed database is byte-for-byte the database a full build
would have made.

⚠ **Only correct if the input file has not changed.** A shard records how many
molecules it holds, not which bytes of the input it came from, so nothing can
tell a shard built from your current file from one built before you edited it.
Resuming over a different file would build a database mixing two collections and
looking entirely valid. That is why the flag exists rather than the behaviour.

⚠ And `--shard` together with `--shards` is now **refused** instead of quietly
building everything. The check tested the flag's value rather than whether you
gave it, so `--shards 16 --shard 0` built all sixteen.

**Substructure search stopped losing molecules**

Four separate defects, found by one question with no oracle in it: *does a
molecule match itself as a substructure query?* It always should. Across three
corpora, **3 221 molecules of 22 423 did not — now none do.**

- A bare two-letter element was read as a different element: `Sc1ccccc1` parsed
  as scandium plus five carbons, six atoms where seven were written. Any query
  holding `S` before an aromatic carbon matched the wrong thing or nothing.
  Phenothiazines are the family that found it.
- A chiral descriptor was stored in one convention by the SMILES reader and
  another by the SMARTS reader, so the two disagreed whenever anything preceded
  the centre — which is nearly always.
- Chirality was compared before the query's neighbours had been matched to the
  target's, which cannot mean anything: a descriptor is a parity over an order.
- A `/` or `\` was read as a demand for a single bond, so a mark next to an
  aromatic ring asked for connectivity the molecule never had.

⚠ **A query that draws a stereocentre now matches both enantiomers again**, and
that is deliberate. Both Arthor and `RDKit` do the same by default — asked on a
3 004-molecule collection, Arthor answers 212 for a chiral query and 212 for its
mirror, `RDKit` 207 and 207 — and this build had been the odd one out for its
whole life, first invertedly and then correctly. **Correct is not the same as
right**: a search that halves your hit set because you drew a wedge is answering
a question you did not ask. Use `qopts=G` to say you meant it.

**Three more `qopts` letters, and two of them were always yours**

- **`S`** and **`N`** are Arthor's, and this build was answering `400` to both.
  A client using either got an answer from the reference and a refusal here.
- **`S`** locks stereochemistry *out*: every atom the query did not already
  speak about must not be a stereocentre. The opposite of what the letter
  suggests.
- **`N`** negates: it returns the molecules that do **not** match. Verified an
  exact complement — on a 2.9 M collection, 689 064 matching and 2 208 735 not,
  summing to the whole.
- **`G`** is ours. It enforces the configurations your query draws.

⚠ Two things `N` refuses rather than fudges. Its count is a **ceiling** where an
ordinary count is a floor, so the rows are withheld until it settles — a
half-finished negation would name rows that are about to match. And a search a
time limit cut short **cannot be negated at all**, because its complement would
contain matching rows permanently.

**Still true, and still limitations**

- A hit whose structure will not fit V2000 is left out of the SD file rather
  than truncated; over 999 atoms or bonds needs V3000, which is not implemented.
- One molecule in 78 935 with stereochemistry comes back from `fmt=sdf` as a
  different isomer, and 164 state less than they could.
- A combination product files under whichever of its drugs is larger, so
  `identity` will not find it under the smaller one.
- Sharding is within one machine, not across machines.
- 211 molecules in 2 897 799 of ChEMBL read a different aromatic system from
  RDKit, **202 of them cases where RDKit's own answer is not a function of the
  molecule**.
- No authentication and no per-client rate limiting. Bind to loopback or put
  this behind something that has them.

## 0.9.0 — 2026-08-24

✅ **No index needs rebuilding.** The format is unchanged at version 3. After a
release that forced every operator to rebuild, that is the first thing worth
saying.

⚠ **A correction to what 0.8.0 told you, and it was about search rather than
export.** The last release said that an isotope written as an explicit hydrogen
and a radical electron are *"lost when the SMILES is read, so they affect search
as much as export"*. **That was wrong.** `[2H]C([2H])([2H])Oc1ccccc1` and
`[O]N1C(C)(C)CC(C)(C)N1[O]` both survive a SMILES round trip untouched; both
defects lived in the molfile writer, and the isotope half was in fact already
fixed by the `M  ISO` line that shipped *in that release*. If you read it and
concluded a deuterated compound could not be searched here — **it could, and it
always could.**

**`fmt=sdf` no longer returns a different molecule than it was given**

Three property lines and one atom-line field closed the last of it. `M  RAD`
carries radical electrons, so a nitroxide stops coming back reduced; V2000's
*valence* field carries a hydrogen the model cannot derive, so a sulfoximine
stops coming back one hydrogen short. Measured on a 100 000-molecule ChEMBL
sample, the class where the SD file is a *different graph* than the input went
**133 → 23 → 8 → 0**.

⚠ The control matters more than the fix: on that sample **exactly one record of
100 000 differs** between the build before the valence change and the build
after, byte for byte. A count of fixes cannot tell a surgical change from a
lucky one.

**Duplicates are answered, never removed**

`GET|POST /dt/{database}/identity?query=...` returns the rows holding the same
compound as your query — the free acid, its sodium salt, its lysine salt — each
saying **how** it merged and what it set aside.

⚠ **The one endpoint here that is ours rather than Arthor's.** Their API has no
notion of identity, so nothing existing changed and a client written against
them never calls it. It needs no stored key and no format change: a salt
contains its own charge parent, so a substructure search on the parent finds the
candidates and the key is computed on those alone.

⚠ **It answers and never acts**, and that is a decision rather than an
unfinished half. A key merges 4.12% of ChEMBL and **99.88% of those merges go
through the "largest fragment is the compound" rule**, which cannot tell a
counter-ion from a second active ingredient. Shown to a chemist that population
is informative; acted on, it silently deletes distinct substances.

**Two things to know before relying on it.** A combination product files under
whichever of its drugs is larger — ask about the larger one and the row appears
with the other named, ask about the smaller and **the row is not there at all**.
And its per-row work is a standardisation rather than a scan step, so ask it
about compounds: benzene against 2.9 M rows rejects 2 440 588 candidates on size
and still runs to its deadline, returning `"complete": false`.

**A long build stops looking like a hung one**

The pass that reads your file and writes the shard now reports like the other
three. It was silent, and it is the *first* thing a build does — on a large
rebuild three shards spent about six and a half hours inside it while the log
showed only the previous shards' tails, which reads exactly like a hang.

⚠ It reports in **bytes**, because it is the pass that discovers how many
molecules there are and so has no molecule count to report against. Every line
now names its `unit`.

**Under the hood, where you should see nothing change**

- Parsers are held to a bound they were not held to before: a molecule or a
  query pattern may never hold more atoms or bonds than its string holds bytes.
  That is the "or an OOM" half of "a bad query is a 400, not a crash or an OOM",
  and nothing had been testing it.
- **12 600 single-edit mutations of this project's real query corpus** run on
  every commit — 4 266 of them parse and 826 run all the way to a match. Random
  characters reach shallow: of 4 096 such strings only 198 parse at all.
- Three corpus golden files now pin what the molfile writer draws and what ring
  and aromaticity perception sees. The second guards the headline correctness
  figure, which nothing in CI had been guarding.

**A defect this release found and did not fix**

⚠ **A substructure query that specifies a stereocentre returns the other
enantiomer.** Ask for the R form of a chiral compound and you get the S row, and
the other way round. Chirality is enforced — exactly one of the two matches —
but inverted.

It was found while verifying this release, by driving the new `identity`
endpoint against a chiral molecule and getting no answer where there plainly
was one. **It is not new**: it reproduces on the 0.8.0 binary you may already be
running, and it is declared here rather than quietly carried for a second
release. Only queries that *write* a configuration are affected; an unspecified
query matches both forms, which is correct.

⚠ `identity` does not inherit it. Its candidate search carries no chirality on
purpose — that search is a prefilter and the key comparison is the predicate,
and **a prefilter stricter than its predicate drops answers**. Fixing that was
the difference between an endpoint that works for chiral drugs and one that
answers "not held" for nearly all of them.

**Still true, and still limitations**

- A hit whose structure will not fit V2000 is left out of the SD file rather
  than truncated; over 999 atoms or bonds needs V3000, which is not implemented.
- One molecule in 78 935 with stereochemistry comes back as a different isomer —
  a fused 29-membered macrolactam the layout refuses by construction — and 164
  state less than they could.
- Sharding is within one machine, not across machines.
- 211 molecules in 2 897 799 of ChEMBL read a different aromatic system from
  RDKit, **202 of them cases where RDKit's own answer is not a function of the
  molecule**.
- No authentication and no per-client rate limiting. Bind to loopback or put
  this behind something that has them.

## 0.8.0 — 2026-08-22

⚠ **Every index must be rebuilt.** The packed molecule changed shape and the
index format moved from version 2 to 3. A shard of the older version is refused
**by name**, loudly, rather than read with the wrong rules — which is what the
version field is for, and why an old shard is not quietly misread into molecules
that are garbage wearing a valid shape.

**Results leave the building as SD files**

`fmt=sdf` returns MDL V2000 records with generated 2D coordinates — the format
every drawing program and registration system opens. It returned a `400` for the
life of this project, because a molfile is a *drawing*: nothing in the file says
cis or trans, a reader works it out from where the atoms sit, and a wrong drawing
is a wrong molecule with nothing marking it as wrong.

It is served now because the drawing was measured to a conclusion rather than
argued about. Against `RDKit` over five corpora — 78 935 molecules carrying
stereochemistry — **78 770 agree, 164 state less than they could, and one states
something false.** That one is a 29-membered macrolactam whose ring shares 27
atoms with its neighbour; the layout refuses a fused macrocycle by construction.

⚠ Two things it does not carry: an isotope written as an explicit hydrogen
(`[2H]` becomes an ordinary H, so a deuterated compound is indistinguishable from
its parent) and radical electrons (a nitroxide comes back reduced). Roughly 20
and 1 records per 100 000 respectively.

⚠⚠ **Corrected after release.** This paragraph originally said both were *"lost
when the SMILES is read, so they affect search as much as export"*. **That was
wrong.** Both molecules survive a SMILES round trip untouched — the defects were
in the molfile writer, which had no line for a mass number and none for an
unpaired electron. The isotope half was in fact already fixed by the `M  ISO`
line **in this release**; the radical half is fixed in the next one. Search was
never affected by either. The sentence is left standing above with its
correction attached rather than quietly edited away.

**An empty answer says how many tautomeric forms your query has**

A substructure search is exact. Draw the enol, search a collection that stores
the keto form, and the answer is zero with no reason attached. The `explain`
object now carries `tautomerForms`.

⚠ **A fact about your query and never about the collection.** "This query has
four forms" is arithmetic on the string you sent; "another of its forms is in
here" would be a statement about the molecules, and this does not make it. The
count includes the form you drew, so `1` means there is no other and rules the
question out. `tautomerFormsComplete: false` means enumeration hit its bound and
the count is a floor.

It runs the reference's own 37 transforms and agrees with it on **94.5%** of a
`ChEMBL` sample, compared set against set. About 20 ms on an answer that already
found nothing, and `--no-tautomer-report` switches it off entirely.

**271 molecules were reported as their mirror image**

A stereocentre with three neighbours and exactly one ring-closure digit came back
as the other enantiomer — a wrong molecule in a highlight and a wrong canonical
key beside it. 0.0094% of `ChEMBL`, and not the kind of small that is also
harmless. **271 fixed, 0 broken.**

**Smaller indexes and faster similarity**

The packed molecule is **8.1% smaller** and a scan **5.2% faster**: an atom with
no unusual property costs one byte instead of two, and a bond that continues the
chain costs its flags byte and nothing else. Across a whole index that is about
2.6%.

Similarity is **about 20% faster** for a separate reason: the scan was walking
each fingerprint's words three times, computing the intersection and then both
popcounts, where the query's count is the same for the whole pass and the
target's was already stored in the index.

**What is still behind**

⚠ Similarity throughput remains the gap, and it now has a shape rather than a
number. On this build, running without the fingerprint codec is **5.4x** faster
than with it — that is a *setting*, and it costs a larger index. A further ~2x
sits in the fingerprint width, and that one stays where it is: 512 bits was
chosen on recall, and recall outranks speed here.

## 0.7.0 — 2026-08-17

A release about running this somewhere other than the machine that built it: a
container image, configuration that refuses rather than guesses, and a build
that gives the disk back when it fails.

⚠ **Nothing about search or chemistry changed.** Answers, indexes and hit sets
are identical to 0.6.0, and no index needs rebuilding.

**Configuration is one validated thing, and it refuses at startup**

Every setting is now reachable as a flag *or* an environment variable — a
container is configured by its environment, not by a command line — with the
flag winning, so an operator overriding a running system beats the image rather
than the reverse. Every flag that worked before still works.

It stops guessing. An unknown flag is an error rather than something ignored,
because a typo that is ignored is a setting you believe you applied. A value
that does not parse names the field and quotes back what it got. And ⚠ **a
contradiction is refused**: `--no-search-limit` removes every bound, so giving
it alongside `--max-seconds` means you believe something untrue about your
server, and picking a winner would leave you believing it.

**`--bind`, and why the default did not change**

The server listened on `127.0.0.1`, hard-coded. That default is the security
posture rather than an accident — the port is the only boundary this product
has — so it stays, and `--bind` / `MOLECULO_BIND` is how anything opts out.

⚠ **The container image sets `0.0.0.0` and has to**: inside a container loopback
reaches nobody, and an image that kept the default would publish a port that
answers nothing. That is exactly how this was found. What it means for you is in
the README's security section: **the container's boundary is the port you map**,
so `-p 127.0.0.1:8080:8080` and `-p 8080:8080` are not the same decision.

**A container image carrying the binary from the release**

Unpacked, not compiled. An image that builds from source is a *different
artifact* from the one the release ritual verified, without the path-leak
checking that keeps a builder's home directory out of a public binary. 15 MB,
unprivileged as uid 10001, databases mounted read-only and never baked in —
a molecule collection is your property and has no business inside an image that
gets copied between registries.

```sh
docker build --build-arg VERSION=0.7.0 \
             --build-arg TARGET=x86_64-unknown-linux-musl -t moleculo:0.7.0 .
docker run --rm -p 127.0.0.1:8080:8080 -v /srv/indexes:/databases:ro moleculo:0.7.0
```

**A failed build gives the disk back**

⚠ Measured on a volume deliberately 72 KB too small, and both halves were
defects. The staging directory used to survive the failure holding everything it
had written — on a 1 020 KB volume that left **zero free**, so the retry failed
for a different reason than the first attempt. And the one useful line,
`No space left on device`, was followed by fifty lines of usage text that pushed
it off the screen. Now: one line, exit 1, nothing left behind, space returned.

Provisioning number that follows from it: **size the disk for roughly twice the
finished index** while a build runs. The sort spills beside it — 6.3 GB of runs
next to a 10.7 GB index at 124 M molecules.

**Still not here**

⚠ `fmt=sdf` is still refused with a `400` naming what is missing. The generator
exists and is close — the format is valid, RDKit reads 3 004 records with zero
warnings, and tetrahedral stereochemistry survives — but **53 molecules of
2 027 still come back with the wrong double-bond geometry**, and shipping an
export that hands a chemist a different isomer is worse than refusing. Use `tsv`
and generate coordinates with RDKit until it is right.

## 0.6.0 — 2026-08-15

An empty answer now tells you why it is empty, the drawing of a hit is no longer
the wrong enantiomer, and the server says something to its operator.

⚠ **One reading change, and it is narrow.** An aromatic ring nitrogen carrying a
hydrogen and a positive charge — `[nH+]` — was read wrongly in *both*
directions. Pyridinium `c1cc[nH+]cc1` was refused where RDKit accepts it, and
the five-membered `c1cc[nH+]c1` and acridinium were accepted where RDKit refuses
them. A cation has no lone pair left to donate, and the rule demanded no explicit
hydrogen rather than counting it. **If your collection contains aromatic
`[nH+]`, rebuild for identical answers** — ChEMBL holds none in the rows this
build accepts, so its agreement figure is unchanged at 99.991%, which also means
ChEMBL cannot tell you whether your collection does.

What did move is the refusal count: re-measured against a fresh ChEMBL download
rather than carried over, **rows this build refuses and RDKit accepts went from
7 to 5**. Four are an aromatic ring containing boron and one is a `[c-][n+]`
ylide. The two acridinium-type rings left that list because 0.6.0 refuses them
*and so does RDKit* — moved out of disagreement rather than fixed.

**An empty structural search explains itself**

A `Substructure` or `SMARTS` search that finds nothing comes back with an
`explain` object instead of a bare zero: which fragment of the query the
collection does not hold, and which `qopts` locks were in force. The second is
the commonest invisible cause of a surprising empty result — `R` stops benzene
matching naphthalene, and nothing in a zero says so.

It costs an index lookup rather than a second search, and a search that *found*
something never computes it. The field is absent from every other response, so a
client written against Arthor's shape never meets it.

⚠ **On a database built before 0.6.0 it answers "I cannot tell", and that is the
honest answer.** The screening index drops a fragment both when nothing carries
it and when more than one row in sixteen does — opposite facts with the same
symptom. 0.6.0 records the second case as well, so absence becomes decisive;
older shards did not, so they report `"decisive": false`, name no fragment, and
say rebuilding is what settles it. Everything else about them works unchanged.

**The mark on a drawn hit was the wrong enantiomer**

The highlight travels inside a notation this build writes, and the writer
reordered an atom's neighbours without flipping the descriptor that is a parity
over that order. Same atoms, same bonds, same formula, same hit set — the other
enantiomer. Every test about constitution passed on both sides of it for the
life of the code. Round-trip fidelity on ChEMBL: **73.82% to 99.990%**.

Hit sets never depended on chirality, so **no index needs rebuilding for this**.
Only what you were shown was wrong.

⚠ Residue, named rather than hidden: **271 molecules of 2.9 M** carry a
three-coordinate chiral nitrogen, sulfur or phosphorus that still comes out
mirrored. Two candidate rules were implemented and measured against RDKit during
this cycle and both were refused — one broke 3 996 molecules of a 4 000 sample,
and the one that fixed 119 while breaking 8 was rejected for scoring by accident
rather than by mechanism.

**The server talks to its operator**

Structured events on stderr, `RUST_LOG` for filtering, `info` by default. A
refused admission is reported — a stream of `503`s could not previously be told
from a broken server. A degraded database warns when it mounts.

⚠ **Query structures are never logged, at any level.** Checked rather than
intended: a run driving searches against a full pool was grepped for the query
that produced them, and it appears zero times.

**Smaller things**

- `index build` tells three different truths where it used to tell one: a
  destination holding a shard, a destination holding something else (where
  `--replace` is *not* the answer and used to be suggested), and an empty
  directory — which now simply builds instead of being refused for holding a
  shard it does not hold.
- The standardiser's choice of which negative keeps its charge no longer depends
  on how the record was spelled. 35 ChEMBL molecules change; 31 move toward
  RDKit's answer and 4 away, because a canonical ranking is not *their* canonical
  ranking.

**Under the hood, and deliberately not wired up**

There is now a canonical form, a 128-bit key over it, and RDKit's standardisation
chain — normalisation catalogue, fragment parent, uncharger, reionizer — ported
and diffed against the original. None of it is reachable from the binary.

⚠ That is a decision, not an omission. Measuring the key over ChEMBL showed 4.12%
of records merging, **99.88% of it through the "largest fragment is the compound"
rule** — which cannot tell a counter-ion from a second active ingredient. Twenty
four ionic liquids file under their shared anion; twenty five combination
antibiotics file under the bigger drug, discarding tazobactam and sulbactam,
which are drugs. Duplicate detection needs a second signal, and shipping it
without one would quietly delete distinct substances.

**Index format**

Additive. A 0.6.0 build records which fragments are too common to index; older
shards lack that and open exactly as before. **No rebuild is required by this
release** — only the `[nH+]` reading above can change answers, and only on
collections that contain it.

## 0.5.0 — 2026-08-11

A database can be more than one shard, the aromatic reading got substantially
closer to the reference, and searches queue instead of trampling each other.

⚠ **Aromaticity changed, so hit sets changed.** 188 molecules of the ChEMBL
corpus read differently than they did in 0.4.0, and the half that matters most
is where this build used to see *less* aromaticity than RDKit — it lost hits a
chemist was looking for. Indexes built by earlier versions still open and still
work; but for identical answers, rebuild.

**A database can be split into shards, and built eight at a time**

`--shards N` cuts an input into N shards and builds them concurrently. Shards
are independent, so this has none of the sequential tail one build has: 50 M
PubChem as eight shards took **26 minutes 44 against 3 h 38 of processor time —
8.17x**. Searches fan out across shards and merge; hit sets are identical to
searching the same molecules as one shard, which is asserted over the query
corpus rather than assumed.

⚠ Budget **3.94 GB** of memory for eight concurrent builds, not the 1.7 GB a
single build's 211 MB would suggest. Each shard build runs its own screening
threads, so the two kinds of parallelism multiply. Turn `--threads` down as well
as `--build-workers` on a smaller machine.

A directory holding an index the old way is still a database and still opens.

**A missing shard makes a database incomplete, not unavailable**

If a shard's directory is gone, the rest still serve. `/dt/data` drops the
missing part from `partCnt`, and **every search over that database carries a
warning naming the shard**. Read it: `recordsTotal` falls *with* the missing
shard, so a degraded answer is internally consistent and looks complete. The
warning is the only thing distinguishing it. A database whose every shard is
gone is refused rather than served as an empty one.

**You can see how much of a database is in memory**

`GET /dt/{db}/data` now reports real page residency per shard and per index —
`incore`, `total`, and a coarse chart — which is what decides whether a query
takes seconds or minutes. Per shard rather than averaged, because a database is
warm or cold in parts and one figure hides the shard that is paging.

**Searches queue rather than fighting**

A wall-clock bound limits one search; it never limited a caller issuing them
faster than they finish, which turned one deadline into a queue of deadlines
where everything times out. Searches now wait behind a bounded pool — one per
core by default — and the wait is charged against the search's own deadline, so
one that queued away its thirty seconds is refused rather than admitted to do
token work. Past the queue depth, a search is refused on arrival.

`time` in a response is now the work and `requestTime` the work plus the wait;
they used to be the same number, reporting a queue wait of zero forever. This is
the split Arthor's own contract defines, and measuring their instance showed
10.7 seconds of queueing against 20 milliseconds of work.

New: `--max-concurrent-searches`, `--max-queued-searches`.

**An exact-formula count converges, and 0.4.0's warning about it is withdrawn**

0.4.0 said a formula count was still a floor because a formula search answers
once. It no longer answers once — it is a job like substructure, publishes as it
goes, and converges across polls. On 124 M it is exhaustive in 16 seconds where
0.4.0 answered `C9H8O4` with 463 and called it final. It is 1246.

**The aromatic reading, and an admission about the reference**

Divergence from RDKit on the ChEMBL corpus went from **399 molecules to 211**,
and full-field agreement from 99.984% to **99.991%**. Four changes did it: the
reference's own fused-ring algorithm replaced four home-grown rules; benzenoid
polycyclics may enclose their own interior carbons; an atom now lends the ring
only what its bonds have left it; and a guard requiring a π bond somewhere was
retired after the reason it existed had been covered elsewhere for two releases.

⚠ **202 of the 211 that remain are cases where RDKit disagrees with itself.** On
a furan or thiophene bridged so its oxygen also sits on a ring of nine atoms or
more, its answer depends on which ring its walk reaches first: the same molecule
read 5 aromatic atoms on 128 of 300 random writings of itself, and 0 on the
other 172. Arthor is stable there and agrees with this build. **The residue that
is genuinely ours is nine molecules.**

**What has not changed**

No authentication, no per-client rate limiting, no notion of a user. Anyone who
can reach the port can search — and a SMARTS of `[*]` with `fmt=tsv` exports the
whole collection. The port is the security boundary and there is nothing behind
it. It listens on loopback by default; keep it there or put it behind something
that authenticates.

Still no canonicalisation, so the same compound from two catalogues is two
unrelated rows. Still no `fmt=sdf`. Sharding is within one machine.

## 0.4.0 — 2026-08-10

The page learned to show why a molecule matched, and two counts learned to stop
lying.

**You can see why a row is a hit**

A structure search now returns each hit with the matched atoms marked, and the
page draws them marked. No other client of this API can do that, because the
match is expressed in the notation itself rather than as a list of atom numbers
that a renderer would have to agree with.

**Click a structure to read it**

The table draws small because it has to fit hundreds of rows. Clicking a drawing
opens it at readable size, with its identifier, its notation, a copy button, and
arrows — or the left and right keys — to walk the hits without going back to the
table.

**An exact-formula count says when it is a floor**

A formula search applies the same wall-clock bound as every other search. When
that bound stopped it, the response used to report a partial count as final: the
same 124 M collection answered one query with 378 hits one minute and 377 the
next, depending on what else the machine was doing. The response now carries how
many molecules were actually examined, and says the count is a floor.

⚠ It is still a floor. Substructure and SMARTS run in the background and their
counts converge as you poll; a formula search answers once. On 124 million rows
it examines about a fifth of the collection in thirty seconds.

**The fingerprint codec is measured, and it is the similarity lever**

`--fp-codec none` is **4.6x the similarity throughput** of the default, for
about 46% more index — 84 M molecules/second against 385 on ten threads, with
the fingerprint column going from 2.98 GB to 7.96 at 124 M. The substructure
scan does not change, because it never reads that column. Compression stays the
default; the flag is there for a deployment where similarity is the whole job.

**Build numbers, measured rather than projected**

0.3.0 said a parallel 124 M build should take about 3.5 hours. Run: **3 h 58**,
a 2.69x gain on 10 h 43. The two screening passes go 6.5x; everything else is
sequential. Ten threads also spend 14% more processor time in total than one and
peak at 849 MB rather than 186 — the wall clock is what improves.

**Also**

- A mark: the page and its browser tab now have one.
- A refused query already named the atom in 0.3.0; the page now shows that
  reason rather than only the reference's wording.

**Known limitations**

- `fmt=sdf` is refused with a `400`; it needs 2D coordinate generation.
- A formula count over a large collection is a floor, as above.
- No canonicalisation, so no duplicate detection and no identity across
  collections.
- No sharding: one collection is one index directory on one machine.
- Only three quarters of a build is parallel, and after that the posting merge
  is the largest single phase; more threads will not touch it.
- 399 molecules in 2 897 819 read a different aromatic system from RDKit, 80 of
  them one homologous series.
- The structure editor draws its own interface and cannot be themed with the
  page.


## 0.3.0 — 2026-08-10

The engine grew an interface, and the build stopped taking a working day.

**A search page, in the binary**

`moleculo serve` now puts a page on the port it listens to. Query field, the
four search types, collections, `qopts` locks, results, export. **Every byte of
it comes from this process** — no CDN, no font service, no depiction service, no
structure resolver — because the deployment this is built for is a corporate
network with no route to the internet. A page that fetches a font from a third
party fails exactly there, and it fails silently: the page renders and the font
never arrives. There is a test that scans the embedded page for external URLs.

- **Draw a query.** A structure editor opens on demand. Drawing writes into the
  query field, the field reads back into the editor, and query features drawn in
  it come out as SMARTS. The field is the source of truth, so typing, pasting
  and drawing all end at the same string.
- **Hits are drawn, not just spelled.** A query is usually written aromatic and
  a catalogue often stores Kekulé, so a correct hit can look like nothing you
  recognise. Structures are painted as rows come into view.
- **A collection.** Star a hit and it is kept in your browser — structure and
  identifier both, so it survives a rebuild that renumbers rows — and exports as
  TSV. It never reaches the server.
- **The count says what it is**: still counting, exact, or a floor with the
  reason and how much of the collection was examined. A number without that
  state is wrong in one of three ways.
- **Sorting sorts the loaded rows** and says so. Sorting 250 of ten million is
  not sorting the result.
- **Settings**: draw structures or not, rows per request, appearance.

**The build is parallel**

The two screening passes are three quarters of a large build and now run on
every core. Measured on 1 M PubChem molecules: 193.6 s on one thread, 45.8 s on
eight, 44.8 s on ten. `--threads` sets it; the machine is asked by default.

**Two builds of the same input remain byte-identical whatever the thread count**,
which the test suite asserts rather than assumes. Memory scales with workers —
111 MB at one, 515 MB at eight — so a build-memory figure now names a thread
count.

**Correctness**

Full-field agreement with RDKit over 2 897 819 ChEMBL molecules: **99.984%**,
from 99.840% in 0.2.0. The aromatic model now applies Hückel's rule only to atom
sets that trace a ring — a fused ring system's union frequently is not one — and
aromatic divergences fell from 4 526 to 399.

Refusals are measured over the whole of PubChem rather than a sample: 42 142 of
124 469 489 rows (0.034%), every one for a valence no element allows, and RDKit
refuses all of them too.

**Fixed**

- A refused query now says which atom was wrong, in a `detail` field beside the
  reference's own wording, instead of only "Invalid SMILES".
- A truncated search reports how many molecules it actually verified, in
  `verified`, instead of leaving a client to infer it from silence.

**Known limitations**

- `fmt=sdf` is refused with a `400`; it needs 2D coordinate generation.
- No canonicalisation, so no duplicate detection and no identity across
  collections.
- No sharding: one collection is one index directory on one machine.
- Only three quarters of a build is parallel; the rest is sequential, which puts
  the ceiling near 4x on a ten-core machine.
- 399 molecules in 2 897 819 still read a different aromatic system from RDKit,
  80 of them one homologous series. Catalogued, not unknown.
- The structure editor draws its own interface and cannot be themed with the
  page.


## 0.2.0 — 2026-08-10

The release 0.1.0 said was in progress. Every limitation it declared except two
is closed, and the index it could not build is built.

**The 12 M ceiling is gone**

0.1.0 shipped with a warning that indexes above roughly 12 M molecules did not
carry a complete similarity index. The cause was a decompression buffer sized by
guesswork — eight times the compressed block — which simply ran out and stopped
writing without an error. It now grows until the block fits, and a build that
cannot complete a pass says which pass and how far it got.

**124 427 347 PubChem molecules are now indexed and searched end to end**, every
slice verified complete. That build took 10.7 hours on one core and 10.7 GB of
disk — 86.4 bytes per molecule, *less* per molecule than the 91.6 a 10 M build
gives, because the screening index compresses better the more rows each feature
holds.

**Search**

- **Formula search works.** In 0.1.0 `type=Formula` was accepted and returned
  nothing, which is indistinguishable from "nothing matched". It is a scan, it is
  order-independent, and `C9H8O4` finds 378 molecules in a 124 M index.
- **Every search carries a wall-clock bound**, 30 seconds by default. 0.1.0
  documented one; no search actually had it. A search that reaches the bound
  returns what it found, marks `recordsFiltered` as a floor, and says so in a
  `warning`.
- **Similarity is refused rather than truncated.** A partial substructure count
  is honestly a floor; a partial similarity is a wrong answer, because
  `recordsFiltered` is the collection size by definition and the histogram would
  become a sample. Over the limit, it is a `503` that says so.
- **Several databases in one request, correctly.** 0.1.0 accepted the request
  and could return molecules that do not match the query: row lists were
  overwritten per database instead of accumulated, and then resolved against the
  wrong collection's records. A benzamide query could return sulfur hexafluoride.
  Fixed, with `partStats` per database, and the test asserts that every returned
  molecule actually matches.
- Similarity scanning is parallel across cores.

**Correctness**

Full-field agreement with RDKit over 2 897 819 ChEMBL molecules: **99.984%**, up
from 99.840%. 477 molecules disagree on any field, against 4 635 before.

The aromatic model now applies Hückel's rule only to atom sets that trace a
ring. A fused ring system's union frequently is not one — perimidine's three
rings enclose naphthalene's junction carbon, a porphyrin's five enclose four
nitrogens — and counting those as circuits was aromatising bridges that neither
RDKit nor the reference implementation aromatises. 4 526 divergences became 399.

Refusals are measured on the whole of PubChem rather than a sample: of
124 469 489 rows, 42 142 are refused (0.034%), all for a valence no element
allows, and RDKit refuses them too. Perchlorates written `[O-]Cl(=O)(=O)=O` and
hypervalent phosphorus written `PF6-` are now read rather than refused.

**Operating**

- **`serve` takes any number of source roots.** Two roots offering the same
  database name is an error, not a silent winner — the name is the collection's
  identity in the API.
- **A build is published by rename.** It writes into `<name>.building` and moves
  it into place when sealed, so a running server never maps a half-built shard.
  Replacing an existing shard requires a higher `--generation`, because row
  identifiers are stable only within one.
- **`POST /admin/reload`** rescans the roots and swaps the catalog while
  in-flight searches finish against their snapshot. Off unless `--enable-reload`.
- **`--build-dir`** makes a `chembl.smi` dropped in a root become the `chembl`
  database. Off unless asked for.
- **`--notify URL`** has a finished build tell a running server to reload.
- A build that dies no longer leaves its spill files behind.

**Fixed**

- `/config` returned an incomplete blob; it now returns every key the reference
  serves, including three that are deliberately empty because this build has no
  depiction service, no resolver and no default database.
- `memInfo` is present on the single-database endpoint and absent from the list,
  which is what the reference does. Asserting one fixture had made both wrong.

**Known limitations**

- `fmt=sdf` is refused with a `400`; it needs 2D coordinate generation.
- No canonicalisation, so no duplicate detection and no identity across
  databases.
- No sharding: one database is one index directory on one machine.
- 399 molecules in 2 897 819 still read a different aromatic system from RDKit,
  80 of them one homologous series. Catalogued, not unknown.


## 0.1.0 — 2026-08-09

First public build.

**Search**

- Substructure and SMARTS search, exhaustive rather than truncated: the reported
  count is the real one.
- `qopts` locks — `R` rings, `C` chains, `Q` charge, `I` isotope, in any
  combination.
- Similarity search with Tanimoto, Dice, Dissimilarity, Manhattan and
  parameterised Tversky, each with its own ranking direction, plus the 256-bucket
  score histogram.
- Fingerprint width is chosen when the index is built (`--bits`, default 512).

**Correctness**

Hit sets and molecule readings are diffed against RDKit over a fixed corpus of
2 897 819 ChEMBL molecules: **99.840% full agreement**, with the remaining
divergences catalogued rather than unknown. Of that corpus, 7 molecules are
refused where RDKit accepts; over 10 M PubChem molecules, 211 are refused and
RDKit refuses all 211 as well.

Benzene on a 3 004-molecule reference database returns 1973 hits, and 1453 with
ring systems locked — the same counts, and the same delta of 520, as the
reference implementation this API is compatible with.

**Index**

- Versioned on-disk format. A reader refuses an unknown version by name rather
  than guessing.
- Out-of-core build: memory stays bounded regardless of input size. 10 M
  molecules build at a peak of 375 MB resident.
- Every slice compressed; 91.6 bytes per molecule on a 10 M PubChem index.

**Serving**

- Arthor-compatible HTTP surface: `/config`, `/dt/data`, `/dt/{db}/data`,
  `GET` and `POST` search across multiple databases, `json`/`tsv`/`csv`.
- A missing, corrupt or out-of-date index takes only its own database out of
  service; the rest keep serving, and the reason is logged by name.

**Known limitations**

- `type=Formula` is accepted but returns no results — not implemented yet.
- `fmt=sdf` is refused with a `400`; it needs 2D coordinate generation.
- No canonicalisation, so no duplicate detection and no stable identity across
  databases.
- Indexes above roughly 12 M molecules do not yet carry a complete similarity
  index. Substructure and SMARTS are unaffected. Fix in progress.
