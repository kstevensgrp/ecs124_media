# ecs124_media

Public media assets for ECS 124 (Theory and Practice of Bioinformatics, UC Davis).

This repository exists so that figures can be referenced by URL from Google Docs
and other documents. Course materials themselves live in the private repository
`ucdavis/ECS124`.

## Layout

Media is organized by subject, one folder per subject:

| folder | subject |
|---|---|
| `unit1_notes/` | figures for the Unit 1 notes |
| `lab1/` | page figures for the Lab 1 writeup (exact matching) |
| `lab2/` | page figures for the Lab 2 and Lab 2 Extra writeups (approximate matching) |
| `lab3/` | page figures for the Lab 3 and Lab 3 Extra writeups (indexing and database search) |
| `lab4/` | page figures for the Lab 4 writeup (genome assembly) |
| `lab5/` | page figures for the Lab 5 writeup (evolutionary trees) |
| `lab6/` | page figures for the Lab 6 writeup (clustering) |
| `unit2_notes/` | figures for the Unit 2 Handout (approximate matching and sequence alignment) |
| `unit3_notes/` | figures for the Unit 3 Handout and the Unit 3 Notes (indexing and database search) |
| `unit4_notes/` | figures for the Unit 4 Notes and the Unit 4 Handout (genome assembly) |
| `unit5_notes/` | figures for the Unit 5 Handout (evolutionary trees) |

## unit1_notes/

Figures for the Unit 1 notes. Each figure is provided twice: an SVG (the vector
source, for slides and print) and a PNG (for Google Docs, which cannot embed SVG).

| figure | what it shows |
|---|---|
| `z-linear-atatag` | Z-LINEAR on P = ATATAG as one figure: the trace table (case, l, r, Z[i] after each step) and one panel for each case — (a) case 1 at i = 2, (b) case 2a at i = 3, (c) case 2b at i = 4 |
| `z-case1-atatag` | (superseded by `z-linear-atatag`) Z-algorithm case 1 at i = 2 on P = ATATAG — no Z-box covers i |
| `z-case2a-atatag` | (superseded) case 2a at i = 3 — the answer lies inside the box, no comparison |
| `z-case2b-atatag` | (superseded) case 2b at i = 4 — the box runs out at r, the scan continues |
| `kmp-f-atatag` | KMP-F on P = ATATAG — Z-boxes over the pattern, and the Z, A, M, S, F arrays |
| `z-boxes-aabcaabxaaz` | the Z-boxes of P = aabcaabxaaz drawn over the pattern, with the Z array underneath |
| `z-case2-inside` | schematic of case 2: index i inside the right-most Z-box, with α, β, twin and known |
| `z-case2a-inside` | schematic of case 2a: Z[twin] < known, so Z[i] = Z[twin] |
| `z-case2b-extends` | schematic of case 2b: Z[twin] ≥ known, so the scan continues past r |
| `z-match-atatag` | Z values of S = P$T for P = ATATAG, T = ATATATAGATA — Z[9] = m marks the occurrence at index 2 of T |
| `kmp-shift-abcxabcde` | the KMP shift for P = abcxabcde aligned at index 2 of T = xyabcxabcxadcdqfeg — mismatch at index 7 of P, Z-boxes and Z values of P, and P shifted by 4 |
| `shiftfree-abcxabcde` | SHIFTFREE on P = abcxabcde — the Z-box P[4:7], the Z[s] and s + Z[s] rows, and the shift[k] and free[k] tables |
| `kmp-trace-abcxabcde` | trace of KMP-MATCH on P = abcxabcde and T = xyabcxabcxadcdqfeg — one row per alignment, with c, k, the shifts, the free characters and the loop's stopping condition (assignments written with ←) |
| `bm-badchar-tpabxab` | Boyer–Moore right-to-left scan and bad character shift for P = tpabxab at index 2 of T = xpbctbxabpqxctbpq (Gusfield's §2.2.1 example, 0-based) |
| `bm-bad-character` | schematic of the bad character rule in three cases: x absent from P, two copies of x left of the mismatch, and copies on both sides (rightmost inside t, shift 1) |
| `bm-good-suffix` | schematic of the good suffix rule: x, y, z, t and t′ (Gusfield Fig. 2.1 redrawn) |
| `ex-zboxes-gatgatgagatg` | Unit 1 Exercises, Exercise 1 (blank worksheet): P = GATGATGAGATG with its indices, room to draw the Z-boxes, and an empty Z[i] row (Z[0] = 12 given) |
| `ex-naive-trace-aacaag` | Unit 1 Exercises, Exercise 2 (blank worksheet): every alignment of the naive method for P = AACAAG and T = GAACAAACAAACAAGC, no comparisons marked, a box per row for the count |
| `ex-kmp-trace-aacaag` | Unit 1 Exercises, Exercise 2 (blank worksheet): every alignment KMP-MATCH examines for the same P and T, rows labelled c − k, no comparisons marked |

## unit2_notes/

Figures for the Unit 2 Handout. Each figure is provided as an SVG (the vector
source) and a PNG (1760 px wide, greyscale, for Google Docs).

| figure | what it shows |
|---|---|
| `hamming-kj-target` | Hamming distance from the patient's 23-character KJ target S1 (CPS1 Q335X) to the wild-type CPS1 sequence (1), the ATP7B intron site (4) and the DNAI7 exon site (5); differing characters shaded |
| `hamming-f508del` | Hamming distance between the CFTR sequence around F508 (S1 = GAAAATATCATCTTTGGTGTTT, 22 characters) and the patient's F508del sequence (S2, 19): (a) S2 at the left end of S1, 5; (b) at the right end, 5; (c) S3 = S2 with three dashes inserted, 3. Overhanging characters are not counted |
| `edit-table-vintner` | the edit distance table for S1 = vintner and S2 = writers (Gusfield Figs 11.1 and 11.2 redrawn): (a) row 0 and column 0 from the base conditions; (b) filled row by row up to D[4][3], with D[4][4] next and the three cells it reads shaded |
| `edit-pointers-vintner` | the same table with every pointer (Gusfield Fig 11.3 redrawn): ← to (i, j − 1), ↑ to (i − 1, j), ↖ to (i − 1, j − 1); the cells on the three traceback paths from (7, 7) to (0, 0) shaded |
| `local-pointers-pqraxabcstvq` | the local alignment (Smith-Waterman) table for S1 = pqraxabcstvq and S2 = xyaxbacsll (the example of Gusfield §11.7) with match 2, mismatch −2 and gap 1, in the layout of `edit-pointers-vintner`: a pointer out of every cell with a positive value; the largest value, 8, is in cell (9, 8), and the cells on the two tracebacks to the zero cell (3, 2) are shaded (axab-cs / ax-bacs and ax-abcs / axba-cs) |
| `gap-types` | the three types of alignment behind the affine gap recurrences (after Gusfield Fig. 11.8, redrawn): an alignment of the first i characters of S1 and the first j of S2 ends with S2[j − 1] opposite a space (type 1, E[i][j]), with S1[i − 1] opposite a space (type 2, F[i][j]), or with S1[i − 1] opposite S2[j − 1] (type 3, G[i][j]); each panel shows the last column and what the rest of the alignment covers |
| `gap-three-tables` | what the three affine gap tables do (a handout version of Lab 2's `fig_three_levels`, after Jones & Pevzner Fig. 6.18, redrawn in the handout's notation): (a) E, V and F as three levels, with each term of the recurrences for cell (i, j) as an arrow: − extend inside E (from (i, j − 1)) and inside F (from (i − 1, j)), + s(S1[i − 1], S2[j − 1]) on the diagonal of V, − open from V[i][j − 1] up to E[i][j] and from V[i − 1][j] down to F[i][j], and + 0 from E[i][j] and F[i][j] to V[i][j]; the note beside V says that the diagonal step G[i][j] is computed on the fly each time and then thrown away; (b) the alignment ctttaac--a-ac / c---cacccat-c of the handout's gap section as a path through the three tables, with what each column adds (match 1, mismatch −1, open 5, extend 1; sum −19) |
| `count-pointers-vintner` | the table of counts for Section 7.1: the grid, pointers and shading of `edit-pointers-vintner` (S1 = vintner, S2 = writers) with N[i][j], the number of paths of pointers from cell (i, j) to cell (0, 0), in place of D[i][j]; borders 1, N[3][3] = 2 + 1 = 3, N[7][7] = 3 (the three traceback paths), largest count 43 in cell (7, 3) |
| `indel-placements` | where one block can be deleted from S1 = ATCATCTTTGGT to leave S2 = ATCATTGGT (n = 12, m = 9, k = 3): (a) the definition of a placement, for i = 4: the block S1[4..6] shaded, the first 4 and the last 5 characters of S1 over S2, with indices; (b) the test at each of the m + 1 = 10 candidate indices: S1 with the block shaded, what is left, and whether it equals S2 (characters that differ from S2 are boxed); only i = 4 and i = 5 pass, reported as positions 5 and 6 |
| `edit-distance-calls` | Appendix A Figure A1: the first three levels of calls made by EDIT-DISTANCE(vintner, writers, 7, 7), drawn left to right (insert, delete, align top to bottom); each box shaded by how many times its pair (i, j) is called in the figure (1, 3, 5 or 7) |
| `art-tour-map` | Appendix A Figure A2: schematic map of downtown Davis for the art tour (north up; 5th–2nd × A–H, Central Park with the 4th Street footpath, cropped just west of A St so the campus and track are not shown, the Amtrak station at the east end of 2nd, the railroad), the 27 kept art pieces as numbered markers placed by street address from Hoshovsky's 2017 map with a key, Downtown Tom at 4th and F |
| `art-tour-davis` | Appendix A Figure A3: the Downtown Davis art tour as a weighted grid after Jones & Pevzner's Manhattan tourist (5th–2nd × A–G, edge weights = art pieces per block from Hoshovsky's 2017 downtown map, proposed thinning; Downtown Tom −2), best route dotted (19), greedy walk dashed (15) |
| `art-tour-recurrence` | Appendix A Figure A4: the art-tour recurrence best[i][j] = max[best[i − 1][j] + south[i][j], best[i][j − 1] + east[i][j]]: (a) the two ways into corner (i, j), from the north along the edge south[i][j] and from the west along the edge east[i][j]; (b) the values at the corner of 3rd and D, node (2, 3), of Figure A3: best[1][3] = 2 and south[2][3] = 1 (D Street), best[2][2] = 9 and east[2][3] = 3 (3rd Street), so best[2][3] = max[3, 12] = 12, with the winning edge drawn heavy |
| `blosum62-taylor` | Appendix A Figure A5: the BLOSUM62 scores with rows and columns in the order of a complete-linkage clustering of the matrix (distance 3 − s(x, y)), the tree on top, positive scores shaded, and the clusters boxed and labelled with the best-matching class of Taylor (1986) as tabulated by Livingstone & Barton (1993): tiny (A G S), proline, positive (K R; Taylor also has H), negative (D E), aromatic (F W Y; −H), aliphatic (I L V + M), charged (D E H K R + N Q), hydrophobic (C F I L M T V W Y; Taylor also has A G H K). Computed from the published matrix (Biopython); no figure from either paper is reproduced |
| `taylor-classes` | Unit 2 Notes section 4: Taylor's (1986) classes of amino acids as a Venn diagram, redrawn in our own layout from the table of Livingstone & Barton (1993): hydrophobic (shaded), polar, small (dashed), with aliphatic, aromatic, charged (positive and negative dotted inside it), tiny and proline; every letter lies inside exactly the sets it belongs to (checked by the generator) |

## unit3_notes/

Figures for the Unit 3 Handout (`keyword-tree-...`, `suffix-tree-...`, `edge-label-...`, `three-occurrences-...`, `generalized-tree-...`) and
the Unit 3 Notes (`node-...`). Each figure is provided as an SVG (the vector
source) and a PNG (1760 px wide, greyscale, for Google Docs).

| figure | what it shows |
|---|---|
| `keyword-tree-she-his-hers` | Unit 3 Handout Figure 1: the keyword tree of the patterns she, his and hers (ten nodes, depth 0 to 4, one character per edge), with a depth scale and grey callouts for the tree words Section 1.2 defines: root, edge, a parent and its child, internal node, leaf, and the shaded subtree of the node h |
| `keyword-tree-suffixes-xabxac` | Unit 3 Handout Figure 2: the keyword tree of the six suffixes of T = xabxac, 19 nodes. It is `suffix-tree-xabxac` with the ten one-child nodes drawn in, small and grey; the root and the nodes u and w are the only internal nodes with more than one child |
| `suffix-tree-xabxac` | Figure 3 (Figure 1 until 2026-11-28): the suffix tree of T = xabxac (Gusfield Fig. 5.1 redrawn, leaves numbered from 0): from the root, a to internal node u (then bxac to leaf 1, c to leaf 4), bxac to leaf 2, c to leaf 5, xa to internal node w (then bxac to leaf 0, c to leaf 3); each edge's letters are spaced one level apart, so a node's height is its string-depth |
| `edge-label-compression-ataaatg` | Unit 3 Handout Figure 4 (from 2026-11-28): edge-label compression on the finished suffix tree of T = ATAAATG$, drawn twice with T and its indices across the top. Left, labels written out; right, the same 12 edges as start,length, the numbers the naive construction stores (7,1; 0,1 with 3,1 (4,4 and 5,3) and 1,1 (2,6 and 6,2); 6,2; and 1,1 (2,6 and 6,2)). It is also the end result of the construction traced in `naive-steps-ataaatg` |
| `edge-label-compression` | (superseded in the handout by `edge-label-compression-ataaatg`) edge-label compression (Gusfield Fig. 6.8 redrawn with 0-based indices and full leaf edges): a fragment of the suffix tree of T = abcdefabcuvw$ drawn twice, with T and its indices across the top. Left, labels written out (abc, then defabcuvw$ to leaf 0 and uvw$ to leaf 6; bc, then defabcuvw$ to leaf 1 and uvw$ to leaf 7); right, the same edges as start,length (0,3; 3,10; 9,4; 1,2; 3,10; 9,4). Until 2026-11-28 the right tree showed first,last index pairs |
| `case3-split-add-leaf` | Unit 3 Handout Figure 5 (from 2026-11-28): Case 3 of INSERT-SUFFIX as a schematic in three panels. (a) the walk is at v and the match stops inside the edge into v, after its first j characters; (b) after v.split(j): v sits at the end of those j characters with edge (start, j), and a new node below it has (start + j, length − j) and what v had (the triangle: v's leaf number or children); (c) after v.add_leaf(p, i): leaf i below v with edge (p, n − p). Heavy lines are the part of the path that matches the suffix. |
| `naive-steps-ataaatg` | Unit 3 Handout Figure 6 (Figure 5 until 2026-11-28 evening): the first four insertions of the naive construction on T = ATAAATG$ (Lab 3's Figure 7 redrawn by the handout's rules), one panel per call of INSERT-SUFFIX: (a) suffix 0, Case 1; (b) suffix 1, Case 1; (c) suffix 2, Case 2 then Case 3, the edge ATAAATG$ split after its first A; (d) suffix 3, Case 2 twice then Case 3. Every node carries the (start, length) of the edge into it and the new leaf edge is drawn heavy; where an edge was split, v marks the node SPLIT was called on (it keeps the top of the edge) and u the new node below it (it takes the rest and the leaf number) |
| `three-occurrences-aw` | (superseded in the handout by `search-ataaatg`, 2026-11-28 night) formerly Unit 3 Handout Figure 7: a fragment of the suffix tree of T = awyawxawxz$ (Gusfield Fig. 5.2 redrawn, leaves numbered from 0): the root, its edge aw to the node where P = aw ends (marked by an arrow), and the subtree below it in full — y awxawxz$ to leaf 0, and x to a node with awxz$ to leaf 3 and z$ to leaf 6; the root's other edges (w, x, y, z, $) are cut short in grey. Same drawing rules as `suffix-tree-xabxac` |
| `search-ataaatg` | Unit 3 Handout Figure 7 (from 2026-11-28 night): three searches in the suffix tree of T = ATAAATG$ (the tree of Figure 4, labels written out). The parts of edges that the patterns match are heavy. P = A is used up at the node with path-label A (square marker); the subtree below it, with leaves 0, 2, 3 and 4, is shaded. P = AAT is used up inside the edge into leaf 3 (square marker after the T of TG$). P = GA falls off the tree after the G of the edge G$ (a tick across the edge at the mismatch, as in `case3-split-add-leaf` panel (a); a cross until 2026-11-28 23:40). |
| `pcr-product` | Unit 3 Handout Figure 8 (from 2026-11-28 night): in-silico PCR on T = CCATGCAAAAAGGTACC$ (Lab 3's pcr_products docstring). Each panel shows T with its indices, the forward primer above it (5' to 3', left to right) and the reverse primer below it, written right to left under its site so that each letter sits under its complement. (a) f = ATG starts at index 2 and the site of r = CTTTTT, AAAAAG, at index 6: product length 10. (b) f = ATGCA and r = CTTTTTG: the site starts at index 5, before f ends at index 6, shaded: no product. Labels are in plain numbers (no a, b, L) since 2026-11-29. |
| `blast-58bp-descriptions` | Unit 3 Notes, section 5 (from 2026-11-29): the instructor's screenshot of NCBI web BLAST (megablast, core_nt, 1000 targets) for the 58 bp longest repeat of the Lab 3 KAT6B region, TGCCTGTAATCCCAGCTACTCGGGAGGCTGAGGCAGGAGAATCACTTGAACCCGGGAG: the Descriptions tab, first 12 rows (all max score 108, query cover 100 percent, E value 7e-20, identity 100 percent). Quantized to 128 colors. |
| `blast-58bp-taxonomy` | Unit 3 Notes, section 5 (from 2026-11-29): the same search, Taxonomy tab: 1019 hits, 997 in Simiiformes (apes, Old World and New World monkeys), 8 under Mus musculus musculus and 14 under eukaryotic synthetic construct. Quantized to 128 colors. |
| `depths-counts-ataaatg` | Unit 3 Handout Figure 9 (Section 3, from 2026-11-29): the suffix tree of ATAAATG$ drawn twice with a value inside every node, mirroring the two panels of `traversal-orders-ataaatg`. (a) string-depths, set in preorder from the root down (the parent's value + the length of the edge): root 0, A 1, AA and AT 2, T 1, leaf i has n - i. (b) leaf counts, set in postorder from the leaves up (the sum of the children's values, 1 at a leaf): root 8, A 4, AA, AT and T 2. Edge-labels in grey beside the edges, leaf numbers below the leaves, internal nodes grey; an arrow at the left of each panel gives the direction in which values pass. Greyscale. |
| `colored-tree-atag-taga` | Unit 3 Handout Figure 10 (Section 4, from 2026-11-29), **in color**: the generalized suffix tree of T = ATAG#TAGA$ (S1 = ATAG, S2 = TAGA; Lab 3's Figure 10 redrawn in the handout's layout). T with its indices on top, S1 underlined red and S2 blue. Every node is a filled circle with a letter: R red (only suffixes of S1 below), B blue (only S2), P purple (both); leaf numbers below the leaves in the leaf's color (leaf 4, the suffix that begins at #, is red). Purple nodes: the root, A, AG, G and TAG; the heavy edge leads to TAG, the deepest purple node. Children drawn letters first, then # and $. Legend at the lower right. 128 colors. |
| `patient-only-strings-kat6b` | Unit 3 Handout Figure 11 (Section 4.4, from 2026-11-29): 42 bases of the KAT6B exon 17 to 18 sequence (indices 3917 to 3958 of the lab's 7,665 bp file) for the reference and for the patient carrying c.4069G>T (Lab 3's individual 4); the changed base (index 3935, hg19 chr10:76,788,651) is shaded and bold, the codon frame is drawn above with codon 1357 marked (GAG, Glu, becomes TAG, stop), and five brackets below mark the five shortest strings that are in the patient and not in the reference: GGAGTA, GAGTAG, AGTAGG, GTAGGA, TAGGAG. Lab 3's Figure 12 redrawn. Greyscale. |
| `mum-definition-kat6b` | Unit 3 Handout Figure 12 (Section 4.5, from 2026-12-09), greyscale, after Delcher et al. 1999 (MUMmer), Figure 1, redrawn with the lab's data: a maximal unique match of the human KAT6B and mouse Kat6b coding sequences, 39 nucleotides (human c.706-744, mouse c.709-747), in capitals and shaded, with 10 neighbors on each side in lower case; a bar joins every pair of equal characters; the two neighbors that end the match (c against g on the left, t against c on the right) are bold on darker shading |
| `mum-chain-kat6b` | Unit 3 Handout Figure 13 (Section 4.5, from 2026-12-09), greyscale, after Delcher et al. 1999, Figure 3, redrawn with the lab's data: the human (6,222) and mouse (5,292) coding sequences as two bars at one scale, every MUM of at least 20 nucleotides (63) as a black block on both, the 60 in the chain (the same order in both, 2,026 nucleotides) joined by grey bands, the 3 out of order (all in the GAG/GAA run of human c.4057-4085) joined by dashed lines; human exon boundaries as ticks and exon 8 (c.1062-1993) shaded; the longest MUM (113, human c.895) labeled. Computed with the Lab 3 reference Node class |
| `mum-gaps-patients` | Unit 3 Handout Figure 14 (Section 4.5, from 2026-12-09), greyscale, after Delcher et al. 1999, Figures 4 and 5, redrawn with the lab's data: the two MUMs (at least 20 nucleotides) of each of three patients' exon 17 to 18 sequences with the reference, as bars above the reference and below the patient's sequence. (a) individual 4, c.4069G>T: MUMs of 3,935 and 3,729, a gap of 1 in both; (b) individual 7, c.5030del: 4,896 and 2,768, a gap of 1 in the reference, none in the patient; (c) individual 5, c.4205_4206del: 4,071 and 3,594, no gap in the reference and an overlap of 2 (CT) in the patient, the reference's CTCT boxed |
| `mum-dotplot-kat6b` | Unit 3 slide outline (slide 8.17, from 2026-12-09), greyscale, after Delcher et al. 1999, Figure 7, redrawn with the lab's data: human KAT6B (x) against mouse Kat6b (y, upward as in `lab3/fig_dotplot`), forward strand: (a) every shared 12-mer, 1,746 dots; (b) the 63 MUMs of at least 20 nucleotides as segments, the 3 out of order circled |
| `suffix-array-ataaatg` | Unit 3 Handout Figure 15 (Section 4.6, from 2026-12-10), greyscale, after Compeau and Pevzner Figs. 9.7 and 9.27, redrawn on the handout's example: the eight suffixes of ATAAATG$ in sorted order with their ranks r, the suffix array SA = [7, 2, 3, 0, 4, 6, 1, 5] and the LCP array [-, 0, 2, 1, 2, 0, 0, 1]; each row's common prefix with the row above shaded; each internal node of the suffix tree (Figure 4) drawn as a vertical line at its string-depth, spanning the rows of its leaves |
| `suffix-array-mums-atag-taga` | Unit 3 Handout Figure 16 (Section 4.6, from 2026-12-10), in color (S1 red, S2 blue, as in `colored-tree-atag-taga`): the suffix array of ATAG#TAGA$ with ranks, SA, the character before each suffix (in this order, with $ for index 0, the Burrows-Wheeler transform), LCP and the sorted suffixes, internal nodes as vertical lines; ranks 8 and 9 boxed (TAG, a MUM), ranks 3 and 4 dashed (AG: T before both) |
| `complexity-profile-kat6b` | Unit 3 Handout Figure 17 (Figure 15 on 2026-12-09, Figure 12 before; Section 5.2, from 2026-11-29): linguistic complexity in 100 bp windows (step 10, plotted at the window's center) along the 7,665 bp from KAT6B exon 17 through exon 18, y axis 0.80 to 1.00; exons 17 (positions 1 to 292) and 18 (3,532 to 7,665) shaded; a dashed line at position 3,936, the base changed in the patient; the lowest window, 0.910, starts at position 3,911. Lab 3's Figure 13 redrawn. Greyscale. |
| `shortest-nonshared-argument` | Unit 3 Notes Figure 6 (section 6, from 2026-11-29), **in color**: a schematic of the argument of Unit 3 Handout Section 4.4, where a shortest substring of S1 that is not in S2 sits in the colored generalized suffix tree. A path of purple nodes from the root to a purple node v, with a brace: the path spells β; an open point inside an edge (the leaves below do not change inside an edge); three edges out of v with their first characters boxed: x (heavy edge to a red child whose subtree has only red leaves; a diamond marks where α = βx ends), y (to a purple child with red and blue leaves: βy is in S2 too) and # (dashed, to a red leaf: x must not be #, the leaf says only that β is a suffix of S1). Legend at the upper right. 128 colors. |
| `shortest-nonshared-atag-taga` | Unit 3 Notes Figure 7 (section 6, from 2026-11-29), **in color**: `colored-tree-atag-taga` with the candidates of SHORTEST-NONSHARED marked in place of the heavy edge to TAG. The one edge from a purple node to a red child that does not begin with # is heavy, from v (path-label β = A) to leaf 0, with its first character T boxed: α = AT. The four edges from purple nodes to red children that begin with # (to leaves 4, 2, 3 and 1) are dashed and grey. 128 colors. |
| `hash-table-chaining-ataaata` | Unit 3 Handout Figure 18 (Figure 16 on 2026-12-09, Figure 13 before; section 6.1, from 2026-11-29), greyscale: a hash table with chaining. Left, the four 3-mers of ATAAATA in the order they are first met (ATA, TAA, AAA, AAT), each as a number in base 4 with A, C, G, T as the digits 0 to 3 (12, 48, 0, 3) and its bin, the number mod 5 (2, 3, 0, 3). Right, the 5 bins: bin 0 holds AAA with index 2, bin 2 holds ATA with indices 0 and 4, bin 3 holds TAA (1) chained to AAT (3), bins 1 and 4 are empty (a slash). |
| `dot-matrix-k1-k2` | Unit 3 Handout Figure 19 (Figure 17 on 2026-12-09, Figure 14 before; section 6.3, from 2026-11-29), greyscale, after Jones and Pevzner Figure 9.7: two dot matrices for CTGATTCCTTAGTCAG (along the top, indices 0 to 15) and GATTCGCTTAGT (down the side, indices 0 to 11). (a) k = 1, 53 dots. (b) k = 2, 14 dots, with the four dots of GATTC on one diagonal and the five dots of CTTAGT on the next each joined by a line. Forward strand only. |
| `pigeonhole-seeds` | Unit 3 Handout Figure 20 (Figure 18 on 2026-12-09, Figure 15 before; section 7.2, from 2026-11-29), greyscale: the pigeonhole argument for seeds. (a) T over P for a pattern of length 15 with d = 2 mismatches (indices 4 and 13, dark), cut into three pieces of 5; pieces 0 and 2 are spoiled and piece 1 (shaded) matches exactly. (b) A pattern of length 23 with 3 mismatches at indices 5, 11 and 17; the four stretches that agree are 5 long each, so no 6-mer is guaranteed. |
| `traversal-orders-ataaatg` | Unit 3 Handout Figure A.2: the 13 nodes of the suffix tree of ATAAATG$ numbered in preorder (left: a node before the nodes below it; root 1) and in postorder (right: a node after the nodes below it; root 13), children taken left to right as drawn. Internal nodes grey, leaves white; no edge labels or leaf numbers. |
| `suffix-tree-xabxa` | Unit 3 Handout Figure 9 (Figure 8 until 2026-11-28 night): the suffix tree of T = xabxa$ (Gusfield Fig. 6.1 redrawn, leaves numbered from 0): from the root, $ to leaf 5, a to an internal node (then $ to leaf 4, bxa$ to leaf 1), bxa$ to leaf 2, xa to an internal node (then $ to leaf 3, bxa$ to leaf 0). Same drawing rules as `suffix-tree-xabxac` |
| `generalized-tree-xabxa-babxba` | Unit 3 Handout Figure 10 (Figure 9 until 2026-11-28 night): the generalized suffix tree of string 1, xabxa$, and string 2, babxba$ (Gusfield Fig. 6.11 redrawn with 0-based indices and the leaf for $ included). A leaf is labeled s,i: the suffix starts at index i of string s; the leaves for a$ (1,4 and 2,5) and $ (1,5 and 2,6) carry two labels. Same drawing rules as `suffix-tree-xabxac` |
| `node-naive-ataaatg` | Unit 3 Notes Figure 2: the first steps of the naive construction for T = ATAAATG$, each node drawn as the lab's Node object in the style of Miller & Ranum's nodes-and-references figures (top row start, length, leaf; bottom row the children dictionary as Python prints it, with a dot and an arrow for each child, the arrow labeled with the child's edge), under the text with its indices: (a) the root alone, 0, 0, None and {}; (b) suffix 0 inserted, the edge ATAAATG$ to leaf 0 (0, 8, 0); (c) suffix 1 inserted, a second edge TAAATG$ to leaf 1 (1, 7, 1) |
| `node-tree-ataaatg` | Unit 3 Notes Figure 3: the finished suffix tree of T = ATAAATG$ (the tree of `lab3/fig_suffix_tree`) drawn the same way, all 13 nodes with the values the lab's reference `build_suffix_tree` gives them and "leaf i" under each leaf |
| `node-tree-order-ataaatg` | Unit 3 Handout Figure A.3: the suffix tree of T = ATAAATG$ as the lab's Node objects, drawn like `node-tree-ataaatg` but with every children dictionary in the order Python holds it (the order in which the naive construction added the children: root A, T, G, $; the node A has T then A) and the children laid out left to right in that order, so the lab's preorder is the figure read top down, left to right. Built from the lab's own build_suffix_tree. (`node-tree-ataaatg` writes the dictionaries in alphabetical order, which is not how Python prints them.) |

## unit4_notes/

Figures for the Unit 4 Notes. Drawings are provided as an SVG (the vector
source) and a PNG (1760 px wide, 128 colors, for Google Docs).

| figure | what it shows |
|---|---|
| `fig_flowcell_clusters` | Unit 4 Notes Figure 1 (PNG only, supplied by the instructor): an illustration of clusters on a flow cell in one cycle of sequencing by synthesis, each spot one cluster colored by its base (A yellow, C red, G blue, T green), with 100 and 20 micron scale bars and the label 1.6 billion |
| `fig_flowcell_25m` | Lab 4 (object-oriented) Figure 0 (PNG only, supplied by the instructor, 2026-11-30): the same illustration of clusters on a flow cell as `fig_flowcell_clusters`, labeled "Approx 25 Million" (the clusters of a MiniSeq flow cell) in place of 1.6 billion, with 100 and 20 micron scale bars |
| `fig_illumina_steps` | Unit 4 Notes Figure 2: the four steps of Illumina sequencing in one row. (1) Library preparation: a genome in three colored regions is cut into fragments, and adapters (black) are added to both ends. (2) Cluster generation: one fragment binds to the flow cell's surface oligos, bridges to a neighbor, and grows into a cluster of copies. (3) Sequencing by synthesis: three clusters each light up with the dye of the base added (A, T, G, colors as in Figure 1), and one camera image per cycle. (4) Assembly: reads colored by the region they come from, one overlap shaded, and the assembled sequence, which is the genome of (1). A wide redrawing of a four-panel educational figure of the Illumina workflow; text in the Unit 3 Handout's figure style |
| `fig_woodchipper_comic` | Unit 4 Slide Outline, slide 3.1 (PNG only, supplied by the instructor, 2026-12-07): a three-panel comic titled "The Human Genome Assembly Problem". (1) A copy of *War and Peace* in front of shelves of books, labeled "1,000 copies" (the human genome is about a thousand times the length of the novel); (2) two scientists in lab coats feeding copies of *War and Peace* into a woodchipper, which sprays shreds; (3) four people buried in a pile of shreds, labeled "Shreds from 30,000 copies" (30-fold coverage) |
| `pacbio-passes` | Unit 4 Notes Figure 5 (Section 4): an original schematic of PacBio sequencing in the mode that reads a molecule many times. Left, one well of the chip in cross-section: a polymerase fixed at the bottom of a well in a metal film on glass, a circular template (strand 1 blue, strand 2 orange, two hairpin adapters black) threaded through it, the new strand dashed, free bases with their dyes, and a flash of light for the base being added. Right, above: the pulses of light from the well over four passes (strand 1, strand 2, strand 1, strand 2) of the read AGATGGT of handout Figure 7, with the adapters between them. Right, below: the four passes lined up, each with one boxed error, and the HiFi read as the majority of each column. Dye colors as in Figure 1 |
| `pacbio-well` | Unit 4 Slide Outline, slide 1.2: the left half of `pacbio-passes` with no labels at all (one well of a PacBio chip in cross-section, the polymerase at the bottom flashing green for the T it adds), and below it, since 2026-12-08, the raw data: the light from the well against time, one pulse in the dye's color per base (AGATGGT, the read of handout Figure 7), on a slightly noisy baseline |
| `repeat-overlap-graph` | Unit 4 Slide Outline, slide 6.2: a repeat in the overlap graph, on positions 2,231 to 2,268 of SARS-CoV-2, where the 8-letter repeat R = AAATTGTC occurs twice. (a) 8 reads of 10, overlaps of 4 or more: 7 true edges and 2 false ones (2 → 7, overlap 5; 6 → 3, overlap 7), both inside R, one each way between the copies. (b) 6 reads of 16, overlaps of 9 or more: no false edge. Computed from the genome |
| `greedy-repeat` | Unit 4 Slide Outline, slide 4.13 (and 6.2): the greedy layout misled by the repeat AGGC in AGGCAGGCTTA (reads AGGCA, CAGGC, GCTTA, threshold 2, handout Section 2.5): the false overlap CAGGC → AGGCA of 4 is accepted first, and the two true edges are then rejected, leaving two chains |
| `cover_science_t2t_2022` | Unit 4 Slide Outline, slide 1.1 (JPG only, supplied by the instructor, 2026-12-08; a journal cover, © AAAS, not a course drawing): the cover of *Science*, 1 April 2022, "Filling the gaps: closing in on a complete human genome" (the T2T special issue), resampled to 440 px wide |
| `cover_genetics_megagenome_2016` | Unit 4 Slide Outline, slide 1.1 (PNG only, supplied by the instructor as `megagenome_cover.gif`, 192 px wide; a journal cover, © Genetics Society of America, not a course drawing): the cover of *Genetics*, December 2016, a painting of a sugar pine (the sugar pine megagenome issue) |
| `cover_nature_1000genomes_2015` | Unit 4 Slide Outline, slide 1.1 (PNG only, supplied by the instructor, 440 px wide; a journal cover, © Springer Nature, not a course drawing): the cover of *Nature*, 1 October 2015 (vol. 526, no. 7571), "End of the beginning: final phase of 1000 Genomes Project maps human genetic variation in open-access resource" |
| `cover_g3_walnut_2018` | Unit 4 Slide Outline, slide 1.1 (PNG only, supplied by the instructor as a GIF, 838 px wide; a journal cover, © Genetics Society of America, not a course drawing): the cover of *G3: Genes, Genomes, Genetics*, July 2018 (vol. 8, no. 7), the oil painting "Walnut Bayou Lane" by Julia B. Smiley, a walnut orchard near Winters, California, for Stevens et al., Genomic variation among and within six *Juglans* species |
| `cover_science_walnut_2025` | Unit 4 Slide Outline, slide 1.1 (JPG only, supplied by the instructor, 2024 px wide; a journal cover, © AAAS, not a course drawing): the cover of *Science*, 3 January 2025 (vol. 387, no. 6729), "All about timing: mating type evolution in walnuts and pecans", for Groh et al., Ancient structural variants control sex-specific flowering time morphs in walnuts and hickories |
| `nanopore-squiggle-levels` | Unit 4 Slide Outline, slide 1.4 (in place of ONT's squiggle-to-basecalled-sequence image, handout Figure B.4): an idealized nanopore squiggle aligned with its basecalled read, after Oxford Nanopore Technologies' figure and with its read (ONT1) and reference. One current level per base (A, C, G, T, dashed, in the dye colors of handout Figure B.1; the order is arbitrary), one column per base; the read's bases are the levels nearest each column's mean (asserted). The one mismatch (reference A, read C) is a noisy column between the A and C levels; a bracket marks GGGG, one level for four bases. A simplification: in a real pore several bases set each level |
| `paper_t2t_fig1b_added` | Unit 4 slides (T2T, slides 1.8 and 6.17): Fig. 1B, the bases the complete genome (CHM13) added to each chromosome, the acrocentric chromosomes darker. One of five crops from Nurk et al., "The complete sequence of a human genome", *Science* 376:44 (2022), © the authors / AAAS, not course drawings; PNG only, cut at 300 dpi from the published PDF supplied by the instructor, with the citation set in light gray in a white strip under the crop |
| `paper_t2t_fig1cd` | Unit 4 slides (T2T, slides 1.8 and 6.17): Fig. 1C–D, the added bases by kind of sequence (centromeric satellites 156.2 Mbp, segmental duplications 44.2, both 24.2, rDNA 9.9, RepMask 1.7, other 1.8), and the size of each human reference by release year, hg4 to CHM13. One of five crops from Nurk et al., "The complete sequence of a human genome", *Science* 376:44 (2022), © the authors / AAAS, not course drawings; PNG only, cut at 300 dpi from the published PDF supplied by the instructor, with the citation set in light gray in a white strip under the crop |
| `paper_t2t_fig2_graph` | Unit 4 slides (T2T, slides 1.8 and 6.17): Fig. 2, the string graph of the assembly: (A) every chromosome, with the rDNA tangles joining the acrocentrics; (B) the 2p11 tangle, its path numbered; (C) the 9q12 loop traversed twice; (D) the short arms of the acrocentrics. One of five crops from Nurk et al., "The complete sequence of a human genome", *Science* 376:44 (2022), © the authors / AAAS, not course drawings; PNG only, cut at 300 dpi from the published PDF supplied by the instructor, with the citation set in light gray in a white strip under the crop |
| `paper_t2t_fig3a_coverage` | Unit 4 slides (T2T, slides 1.8 and 6.17): Fig. 3A, HiFi and ONT read depth along the whole genome, chromosome 1 to X, with the marker, Hets, Issues and Issues (GRCh38) rows. One of five crops from Nurk et al., "The complete sequence of a human genome", *Science* 376:44 (2022), © the authors / AAAS, not course drawings; PNG only, cut at 300 dpi from the published PDF supplied by the instructor, with the citation set in light gray in a white strip under the crop |
| `paper_t2t_fig5a_frg1` | Unit 4 slides (T2T, slides 1.8 and 6.17): Fig. 5A with its legend, the FRG1 paralogs chromosome by chromosome, CHM13 above GRCh38. One of five crops from Nurk et al., "The complete sequence of a human genome", *Science* 376:44 (2022), © the authors / AAAS, not course drawings; PNG only, cut at 300 dpi from the published PDF supplied by the instructor, with the citation set in light gray in a white strip under the crop |
| `kmer-n50` | Unit 4 Slide Outline, slide 6.7: the N50 of the de Bruijn contigs of the Lab 4 reads against k, for k = 9 to 41 (the N50 column of the lab's `kmer_experiment.csv`), in the style of Lab 4, Figure 8: 416 at k = 13, 8,897 at k = 18, then 29,888 at k = 19, when 6 contigs become 2; a dashed line at the genome's 29,903 bases |
| `kmer-valley` | Unit 4 Slide Outline, slide 6.14: the number of contigs against k for k = 9 to 150, the length of a read (log scale), computed with the lab's solution on the lab's reads: 12,300 at k = 9, 2 from k = 19, 1 for k = 34 to 61 (shaded), 2 at k = 62 (one 62-mer of the genome is in no read), 11 at k = 101, 1,074 at k = 141. The left wall is the repeats, the right wall the k-mers of the genome that are in no read |
| `kmer-histogram-24` | Unit 4 Slide Outline, slide 6.12.5: the 24-mer histogram of the Lab 4 reads (3,000 simulated reads of 150 bases, one strand, no errors), counted with Jellyfish 2.3.1 (`jellyfish count -m 24`, then `jellyfish histo`; Marçais and Kingsford, *Bioinformatics* 27:764, 2011): for each count, the number of distinct 24-mers seen that many times. 381,000 24-mers, 29,871 distinct (every 24-mer of the genome); peak at 12 and 13; 3 seen once (the first three 24-mers of the genome); a dashed Poisson curve with the same mean, 12.8. Counting canonical 24-mers (`-C`) gives the same histogram |
| `paper_t2t_fig1a_ideogram` | Unit 4 slides (T2T): Fig. 1A, the ideogram of every CHM13 chromosome, with the GRCh38 gaps and issues it fixed (black), centromeric satellites and segmental duplications. A crop from Nurk et al., "The complete sequence of a human genome", *Science* 376:44 (2022), © the authors / AAAS, not a course drawing; PNG only, cut at 300 dpi from the published PDF supplied by the instructor, with Fig. 1C (the pie chart printed beside chr10-chr13) whited out and the citation set in light gray in a white strip under the crop |
| `human-karyotype-chm13` | Unit 4 slides (T2T): a karyotype of the complete human genome, T2T-CHM13v2.0 (its Y from HG002), one copy of each chromosome, to scale and aligned at the centromeres, with G-bands; chromosome 1 labeled telomere, short arm (p), centromere, long arm (q); satellite arrays in an orange strip beside each chromosome, rDNA in blue on the short arms of 13, 14, 15, 21 and 22, telomeres as green caps (drawn larger than to scale). Drawn from the T2T Consortium's annotation (github.com/marbl/CHM13: chm13v2.0_cytobands_allchrs.bed, chm13v2.0_censat_v2.1.bed, chm13v2.0_telomere.bed); every chromosome's two telomeres and the rDNA's five chromosomes are asserted |
| `sarscov2-niaid-tem` | Unit 4 Slide Outline, slide 1.7: SARS-CoV-2 particles, isolated from a patient in the U.S., emerging from the surface of a cultured cell; colorized transmission electron micrograph by NIAID Rocky Mountain Laboratories, CC BY 2.0, not a course drawing. JPG only, from the copy on Nature's collection page "Coronavirus and COVID-19 updates" (3060 px), resampled to 1600 px wide, with the credit in light gray under it |
| `paper_wu_edfig3_coverage` | Unit 4 Slide Outline, slide 1.7: Extended Data Fig. 3, the depth of the reads along the assembled genome (29,901 of 29,903 bases covered); a crop from Wu et al., "A new coronavirus associated with human respiratory disease in China", *Nature* 579:265 (2020), CC BY 4.0, not a course drawing; PNG only, the crop Lab 4 used before its schematic (labs repo `ab7aadd`, `lab4/paper_figures/`), with the citation and license set in light gray in a white strip under it |
| `paper_wu_fig1_genomes` | Unit 4 Slide Outline, slide 1.7: Fig. 1, the genes of the new virus beside the bat coronavirus SL-CoVZC45 and SARS-CoV Tor2 (the original of Lab 4, Figure 1); a crop from Wu et al., "A new coronavirus associated with human respiratory disease in China", *Nature* 579:265 (2020), CC BY 4.0, not a course drawing; PNG only, the crop Lab 4 used before its schematic (labs repo `ab7aadd`, `lab4/paper_figures/`), with the citation and license set in light gray in a white strip under it |
| `nonbranching-exploded` | Unit 4 Slide Outline, slide 5.17: the graph of handout Figure 11 (`nonbranching-paths`) exploded into its four contigs, AGATG, ATGGTTATG, ATGTCATG and ATGC, each piece in its own shape, every edge solid black, pulled apart; the branching node ATG copied into every piece that uses it (six copies: the end of AGATG, both ends of each loop, the start of ATGC), kept together in the center, where ATG was. No title or footnote (they are the slide's presenter notes). Each piece spells its contig and the pieces hold all 14 edges (asserted). Generator `fig_exploded.py`, beside `figs3.py` |
| `overlap-order-chance` | Unit 4 Slide Outline, slide 3.4: left, ATTAGACCTG over CCTGCCGGAA with their overlap of 4 shaded, and the other way around with its overlap of 1 (both asserted with the lab's `overlap`); right, the chance that an overlap of a given length matches by accident, 4 to the power minus the length, on a log scale from 0 to 50, with 1 in 4, 1 in a million (10), 1 in 10^15 (25) and 1 in 10^30 (50, the lab's threshold) marked. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `olc-three-steps` | Unit 4 Slide Outline, slide 4.2: overlap, layout, consensus on the four reads of slide 4.14 with a threshold of 4, computed with the lab's `overlap_graph`, `greedy_layout` and `spell_contigs`: the overlap graph (three edges of 7, two of 4), the layout (the three 7s; the 4s dashed gray), and the reads staggered by 3 over the contig ATTAGACCTGCCGGAATAC. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `greedy-three-conditions` | Unit 4 Slide Outline, slide 4.10: the greedy layout's test of an edge a → b (dashed) against the edges already in the layout (solid), in four small panels: accepted; rejected, a has a successor; rejected, b has a predecessor; rejected, b is the first read of a's chain. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `m-plus-2-window` | Unit 4 Slide Outline, slide 6.3: the M + 2 rule on the 17-letter repeat ATCAGACAACTACTATT of SARS-CoV-2 (positions 3,255 and 14,836, shaded, with 8 letters on each side): at k = 18 a node is the 17 letters, one node in two places; at k = 19 a node of 18 letters takes in a letter beside the repeat (red: A and T on the left, C and T on the right), four nodes each in one place. Asserted from the genome. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `cag-run-same-graph` | Unit 4 Slide Outline, slide 6.10: a run of 26 copies of CAG and a run of 40, to scale, between gray flanks, with one 31-mer bracketed; below, the de Bruijn graph for k = 31 that both give, a loop of three nodes, (CAG)10, (AGC)10, (GCA)10, entered and left at (CAG)10, traversed 16 and 30 times. The equal 31-mer sets and the counts are asserted; the flanks are schematic, not HTT's sequence. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `lost-counts-euler` | Unit 4 Slide Outline, slide 6.11: the 3-mers of TAATAACTAATTAC as edges between 2-mers, in the layout of `konigsberg-dna`: left, all twelve (TAA three times, AAT twice), where only TA and AC are unbalanced; right, the nine distinct ones, where TA, AA, AT and AC are. Each node has its in and out counts; unbalanced nodes are shaded. Asserted. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `np-classes` | Unit 4 Slide Outline, slide 7.3: P inside NP, NP-hard overlapping NP, the overlap labeled NP-complete, with the unit's problems placed: Eulerian path and the problems of Units 1 to 3 in P; Hamiltonian path, satisfiability and Steiner tree NP-complete; shortest superstring, the traveling salesman's cheapest tour and the most parsimonious tree NP-hard outside NP. Marked "drawn as if P ≠ NP". No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g4.py` |
| `reads-coverage` | Unit 4 Slide Outline, slide 3.2: the 60-letter opening of War and Peace with 15 reads of 12 letters copied from it (seeded; every letter covered), each drawn where it came from; two neighboring reads outlined with their overlap of 6 shaded; below, the depth at every letter (1 to 5) with a dashed line at the mean, 3, the coverage. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g23.py` |
| `spell-contigs-merge` | Unit 4 Slide Outline, slide 4.14: SPELL-CONTIGS on the four reads of slide 4.14: the layout chain with its three overlaps of 7, and the contig after each merge, the 7 overlapped letters shaded and the 3 new letters blue, ending in ATTAGACCTGCCGGAATAC. Computed with the lab's `greedy_layout`, `merge` and `spell_contigs`. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g23.py` |
| `kmer-composition` | Unit 4 Slide Outline, slide 5.1: CAATCCAAC with its five 5-mers staggered under it; the same 5-mers in alphabetical order as boxes; a solid arrow "composition" one way and a dashed arrow "string reconstruction?" back. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g23.py` |
| `spell-path` | Unit 4 Slide Outline, slide 5.4: the path AGA, GAT, ATG, TGG, GGT as nodes, and under it the nodes written one letter further along each time, the last letter of each later node blue, over the spelled string AGATGGT. No title or footnote: the explanation is in the slide's presenter notes. Generator `figs_g23.py` |
| `sequencing-timeline` | Unit 4 Slide Outline, slide 1.2, after the instructor's sketch: five technologies, each a small icon of its raw data with its name above and its year below (Sanger, gel 1977; ABI capillary 1999; Illumina 2006; PacBio 2011; Oxford Nanopore 2014), joined by one thick, semitransparent blue arrow in three rows. Icons in the colors of the Lab 2 gel, the Lab 3 traces, handout Figure B.1's dyes and `pacbio-well` |
| `gel-crop` | Unit 4 Slide Outline, slide 1.2: a cropped copy of `lab2/fig_riordan_f508_gel` (the B primer, cystic fibrosis gel: lanes G A T C, its bands and the sequence read from them), cut from the published PNG; the SVG is the source with a cropped viewBox |
| `capillary-crop` | Unit 4 Slide Outline, slide 1.2: a cropped copy of `lab3/fig_claytonsmith_sanger` (individual 4's trace, AGAGGAGG(G/T)AGGAGGA, without the title and arrow), cut from the published PNG; the SVG is the source with a cropped viewBox |
| `n50-three-panels` | Unit 4 Handout Figure 12 (3.6) and Unit 4 Slide Outline slide 5.19, after the instructor's sketch: the 15 contigs of the Lab 4 SARS-CoV-2 reads at k = 16 (30,091 bases) as the lab's `contigs` returns them; sorted longest first, with the median (1,293, the 8th) and the N50 (4,802, the 3rd, in blue); and the running total row by row, crossing 50% at the N50. 760 wide, as the handout's figures. The shortest contigs are drawn longer than to scale |
| `places-map` | Unit 4 Slide Outline, slide 2.1: an original cartoon map of the lower 48 states (the Census Bureau's cartographic boundary from us-atlas, Albers projection, simplified and rounded; light gray land, state borders, heavy outline) with eight cities as nodes (Davis, San Francisco, Los Angeles, Seattle, Austin, Chicago, New York, Miami) and eleven one-way routes between neighboring cities as arrows, each with its straight-line distance in miles rounded to ten. Davis is drawn about 40 miles north-east of its place so that the short edge to San Francisco can be seen. The SVG has two groups, `map` and `graph` |
| `places-graph` | Unit 4 Slide Outline, slide 2.2: the group `graph` of `places-map` alone on the same canvas, so that the two images register exactly and the map can fade away. A directed graph of 8 nodes and 11 edges: the cycle Davis, San Francisco, Los Angeles, Austin, Miami, New York, Chicago, Seattle, Davis, and the edges Austin to Chicago, Chicago to Miami and Davis to Chicago. With the edges added in that order, the lab's `depth_first_order` from Davis returns New York, Miami, Seattle, Chicago, Austin, Los Angeles, San Francisco, Davis |
| `places-postorder` | Unit 4 Slide Outline, slide 2.3: the postorder of the graph of `places-graph` from Davis, in the layout of `depth-first-stack`. Left, the graph with each edge drawn by what the walk finds at its end (a city it pushes, solid; a city still on the stack, blue dashed; a finished city, gray dotted) and each city numbered by its place in the postorder. Right, the stack and the order after each of the 20 steps, grouped into the six steps of the slide's presenter notes. Generated by running the walk of the lab's `depth_first_order` and checked against it: NY, Miami, Seattle, Chicago, Austin, LA, SF, Davis |
| `cp-overlap-genome-order` | Unit 4 Slide Outline, slide 4.1: the overlap graph of the 15 3-mers of TAATGCCATGGGATGTT, one node for each 3-mer (three ATG's), 27 edges, drawn in the genome's order so that the genome is the path along the row; redrawn after Compeau & Pevzner Fig. 3.7. Same canvas as `cp-overlap-sorted` |
| `cp-overlap-sorted` | slide 4.1: the same graph with the 3-mers in alphabetical order, the genome's path hidden; after C&P Fig. 3.8 |
| `cp-overlap-two-paths` | slide 4.8: the sorted graph twice, with a path through every node highlighted: (a) TAATGCCATGGGATGTT, (b) TAATGGGATGCCATGTT (CC and GG swapped, same 3-mers); after C&P Fig. 3.9 |
| `cp-glue-path` | slide 5.6: TAATGCCATGGGATGTT as a path of 15 3-mer edges between 16 2-mers, the three AT's, three TG's and two GG's shaded; after C&P Fig. 3.12 |
| `cp-glue-debruijn` | slide 5.6: the nodes glued: the de Bruijn graph, 11 nodes and the same 15 edges (three AT→TG, a loop at GG), shading kept; after C&P Fig. 3.13 |
| `cp-two-graphs` | slide 5.8: (a) the sorted overlap graph of the 15 3-mers above (b) their de Bruijn graph; after C&P Fig. 3.17 |
| `cp-euler-balance` | slide 5.10: (a) a balanced, connected graph (two triangles through A); (b) the same with one edge more, E→C, so E has in 1, out 2 and C in 2, out 1: an Eulerian path from E to C; (c) a balanced graph that is not connected; after C&P Figs. 3.19 and 3.20 |
| `cp-euler-add-edge` | slide 5.10: the de Bruijn graph of TAATGCCATGGGATGTT with TA (in 0, out 1) and TT (in 1, out 0) marked and a dashed added edge TT→TA that balances every node; after C&P Fig. 3.25 |
| `cp-read-breaking` | slide 6.13: four 10-base reads (starts 1, 4, 7, 11) over the first 20 bases of SARS-CoV-2 (ATTAAAGGTTTATACCTTCC), and a square for each k-mer of the genome filled if a read holds it: 4 of 11 10-mers, all 16 5-mers; after C&P Fig. 3.37 (new example) |
| `jp-superstring-binary` | slide 4.9: the eight binary 3-mers end to end (24 letters) and in the shortest superstring 0001110100 (10 letters), with the 3-mers stacked under it; after Jones & Pevzner Fig. 8.14 |
| `jp-overlap-binary` | slide 7.4: the overlap graph of the eight binary 3-mers with the 14 edges of overlap 2, the path spelling 0001110100 in blue and numbered; after J&P Fig. 8.15 |
| `jp-benzer` | new slide 2.4: (a) five deletions A–E as bars under a gene, and their interval graph (an undirected edge per overlapping pair); (b) the house graph, which no intervals give (checked by brute force); after J&P Figs. 8.12 and 8.13 |
| `jp-icosian` | slide 7.1: Hamilton's icosian game as the graph of a dodecahedron (20 nodes, 30 edges), with a Hamiltonian cycle found by search drawn in blue and the places numbered in tour order; after J&P Fig. 8.11 |
| `warpeace-debruijn-1` | slide 5.6 (alternative introduction of the graph), step 1 of 3: the opening of *War and Peace* (60 letters) with the cuts of `scraps-three-copies`, where each copy has lost two more scraps (two kept a copy); the de Bruijn graph for k = 6 (nodes are 5-mers, `_` is a space, 14 nodes to a row). Copy 1 keeps " so Genoa and Lucca are now " and " estates": 26 of the 55 6-mers, 2 pieces |
| `warpeace-debruijn-2` | step 2: copy 2 (blue) keeps "ince, so Genoa" and "e now just fam": 39 of 55, still 2 pieces |
| `warpeace-debruijn-3` | step 3: copy 3 (vermilion) keeps "Well, Prince, so " and "t family estates": all 55, one piece, and the path through every edge spells the text. k = 6 is the largest k with every k-mer of the text in a kept scrap; no 5-mer repeats |
| `scraps-three-copies` | Unit 4 Handout Figure 1 (1.1): the opening words of War and Peace three times, each copy cut into scraps at different places, one scrap lost; a blue column marks a letter that lies in a scrap of every copy (3-fold coverage) Copy 1's cut at 27 removed 2026-12-08, so its second scrap is " so Genoa and Lucca are now " (four scraps). |
| `graph-terms` | Unit 4 Handout Figure 2 (1.3): a directed graph on nodes u, v, w, x, y with six edges, the in-degree and out-degree of every node, and the path u → v → w → x → y drawn heavy |
| `two-graphs-acgttcac` | Unit 4 Handout Figure 3 (1.4): the reads ACGTT, GTTCA, TTCAC of ACGTTCAC as an overlap graph (reads are nodes, overlaps of 2 or more are weighted edges) and as a de Bruijn graph (4-mers are edges between 3-mers) |
| `overlap-merge` | Unit 4 Handout Figure 4 (2.2): ATTAGACCTG and CCTGCCGGAA aligned on their overlap of 4, and MERGE(a, b, 4) = ATTAGACCTGCCGGAA |
| `overlap-graph-prefix-index` | Unit 4 Handout Figure 5 (2.3): the dictionary of 2-letter read prefixes, the three lookups for a = ACGTT, and the overlap graph of ACGTT, GTTCA, TTCAC for min_overlap = 2 |
| `greedy-layout` | Unit 4 Handout Figure 6 (2.5, 2.6): the four edges in greedy order with accepted or rejected and why, the layout drawn on the graph (rejected edges dashed), and the chain spelled as ACGTTCAC |
| `read-path-agatggt` | Unit 4 Handout Figure 7 (3): the read AGATGGT cut into its four 4-mers, each an edge from its first three letters to its last three; the five 3-mers as nodes and the read as the path that visits them; the path spelled back into the read, the last letter of each later node (which SPELL-PATH adds) in blue |
| `debruijn-agatggttatgtcatgc` | Unit 4 Handout Figure 8 (3.2): the 14 4-mers of AGATGGTTATGTCATGC as edges between 3-mers, with ATG (in 3, out 3) at the center of two loops |
| `konigsberg-dna` | Unit 4 Handout Figure 9 (3.3): Euler's seven bridges of Königsberg (schematic map) beside the de Bruijn graph of the distinct 3-mers of TAATAACTAATTAC, laid out alike, TA on the island |
| `stack-walk` | Unit 4 Handout Figure 10 (3.4): the graph of the eulerian_path docstring, with the first walk 6 7 8 9 6 3 4 heavy and the detour 3 0 2 1 3 gray, and the stack and path after each step |
| `nonbranching-paths` | Unit 4 Handout Figure 11 (3.5): the same 4-mers as Figure 8, as a set, with the four maximal non-branching paths AGATG, ATGGTTATG, ATGTCATG and ATGC |
| `repeat-tangle` | Unit 4 Handout Figure 12 (4.1): a genome a, R, b, R, c with two copies of a repeat R, and its de Bruijn graph when a node fits inside R: one path for both copies, with two edges in and two edges out |
| `k-thresholds` | Unit 4 Handout Figure 13 (4.2): the de Bruijn graph of the distinct k-mers of AGATGGTTATGTCATGC at k = 3 (ATG is an edge; 7 contigs, no Eulerian path), k = 4 (ATG is a node; 4 contigs, two Eulerian paths) and k = 5 (a path of 14 nodes; 1 contig) |
| `lost-counts` | Unit 4 Handout Figure 14 (4.3): TGAAAAAGGC (SARS-CoV-2 positions 433 to 442) at k = 4, with the loop AAAA at the node AAA, and what the assembler returns at k = 3, 4, 5 and 6 |
| `kmer-window` | Unit 4 Handout Figure 15 (4.4): nine reads over a genome, and which of them contain a short k-mer (4) and a long one (1); a read contains a k-mer only if it starts at one of L − k + 1 places |
| `karp-tree` | Unit 4 Handout Figure 16 (6): Karp's 21 NP-complete problems as an indented tree of reductions from SATISFIABILITY, with the two Hamilton circuit problems and Steiner tree in blue (1000 px wide) |
| `graph-edges-out-in` | Unit 4 Handout Figure A.1 (Appendix A.1): what a Lab 4 `Graph` holds. (a) the overlap graph of ACGTT, GTTCA and TTCAC (threshold 2) with its `edges_out` and `edges_in` dictionaries; (b) the de Bruijn graph of the 3-mers of CAGCAG, where CAG occurs twice and is two edges from CA to AG |
| `depth-first-stack` | Unit 4 Handout Figure A.2 (Appendix A.2): the graph of the `depth_first_order` docstring (A→B, B→C, C→A, B→D) with its `unused` lists, and the stack and the order after each step of `depth_first_order("A")`, which returns D, C, B, A |

## lab1/

Page figures for the Lab 1 writeup (Unit 1, exact matching). Only figures that
appear on the student-facing lab page are published here. Each is provided as an
SVG (the vector original, the same file the Canvas page uses) and a PNG
(1760 px wide, for Google Docs). File stems match the lab's own image names.

| figure | # | what it shows |
|---|---|---|
| `fig_locus` | 1 | the CPS1 Q335X target site on both strands, with the 20 nt protospacer, the PAM and the variant position marked |
| `fig_texts` | 2 | distinct 12-mer fraction and GC content for the three 50,000 bp texts |
| `fig_strand` | 3 | a read matching the reference directly, and a read matching only after reverse complementation |
| `fig_comparisons_example` | 4 | example line chart of character comparisons against pattern length for naive, Boyer–Moore and KMP, computed on different data |
| `fig_mapping_example` | 5 | example histogram of how many positions each read maps to, computed on different data |
| `fig_mismatch_ladder` | 6 | four sequences aligned against the guide at 0, 1, 3 and 5 mismatches |

## lab2/

Page figures for the Lab 2 and Lab 2 Extra writeups (Unit 2, approximate
matching). Each is provided as an SVG (the same file the Canvas page uses) and a
PNG for Google Docs: 1760 px wide for the original drawings, and the
instructor's own 2x-3x export for the schematics. File stems match the lab's
own image names. Schematic redrawings of published figures are published here;
the original paper figures are not.

| figure | where | what it shows |
|---|---|---|
| `fig_riordan_f508_gel` | Lab 2 Fig. 1, Lab 2 Extra Fig. 1 | schematic of the normal and cystic fibrosis sequencing gels around F508del, read with the B primer (forward strand) and D primer (reverse strand); after Riordan et al., *Science* 245:1066 (1989), Fig. 4 |
| `fig_f508_site` | Lab 2 Fig. 2 | CFTR exon 11 with codons N505 to V510 and two ways to place the 3-base deletion. |
| `fig_hamming_vs_edit` | Lab 2 Fig. 3 | Reference and patient aligned position by position with ten mismatches, then with a gap and no mismatches. |
| `fig_dp_grid` | Lab 2 Fig. 4 | A 13 by 10 table of edit distances with the optimal paths highlighted. |
| `fig_riordan_f508_sequence` | Lab 2 Fig. 5 | schematic of four lines of CFTR cDNA (1441-1680) with the translation above, the F508 12-mer shaded and the three deleted bases bracketed; after Riordan et al. 1989, Fig. 2 (excerpt) |
| `fig_ingram_hbs` | Lab 2 Fig. 6 | schematic of Ingram's two-dimensional map of peptide No. 4: ten labelled spots, solid outlines for hemoglobin A, dashed for hemoglobin S; after Ingram, *Nature* 180:326 (1957), Fig. 1 |
| `fig_sickle` | Lab 2 Fig. 7 | Two protein sequences differing at residue 6, and a bar chart of substitution costs. |
| `fig_brunkow_nw_alignment` | Lab 2 Fig. 8 | schematic of mouse and human FOXP3 aligned with Needleman-Wunsch: identity bars, the forkhead domain shaded, the scurfy site starred; after Brunkow et al., *Nat Genet* 27:68 (2001), Fig. 5 |
| `fig_wildin_forkhead` | Lab 2 Fig. 9 | schematic of the forkhead domains of human and mouse scurfin aligned with HNF3-gamma and Genesis, with the IPEX mutations on top; after Wildin et al., *Nat Genet* 27:18 (2001), Fig. 1 |
| `fig_global_local` | Lab 2 Fig. 10 | A dot plot of FOXP3 against FOXA3 with the local alignment path in the forkhead domain. |
| `fig_brunkow_scurfy_insertion` | Lab 2 Fig. 11 | schematic of the *Foxp3* exons with the wild-type and scurfy sequences of exon 8; after Brunkow et al. 2001, Fig. 1b |
| `fig_three_levels` | Lab 2 Fig. 12 | Three stacked grids labelled with the stub's tables E, V and F (upper, middle and lower level) with the edges between them. |
| `fig_cooptimal` | Lab 2 Fig. 13 | Six alignments of the same two 12-base sequences, two of them highlighted. |
| `fig_tan_vcf` | Lab 2 Fig. 14 | schematic of one CA deletion in a CA repeat written four ways in VCF, only one normalized; after Tan, Abecasis & Kang, *Bioinformatics* 31:2202 (2015), Fig. 1 |
| `fig_counts` | Lab 2 Fig. 15 | Bar chart of 600, 20 and 4 optimal alignments on a log scale. |
| `fig_fitting` | Lab 2 Extra Fig. 2 | A line plot of edit distance against chr7 position with one sharp dip to 3 inside exon 11. |
| `fig_band` | Lab 2 Extra Fig. 3 | An edit-distance table with only a diagonal band of cells filled. |
| `fig_two_rows` | Lab 2 Extra Fig. 4 | A grid in which only two adjacent rows are kept. |
| `fig_band_example` | Lab 2 Extra Fig. 5 | Example line chart of percent of cells filled and percent of reads resolved against k. |
| `fig_riordan_nbf_alignment` | Lab 2 Extra Fig. 6 | schematic of three conserved segments of CFTR's nucleotide-binding domains aligned with the same segments of 18 other proteins, F508 starred; after Riordan et al. 1989, Fig. 6 |
| `fig_cube` | Lab 2 Extra Fig. 7 | A cube with arrows from seven corners to the eighth. |

## lab3/

Page figures for the Lab 3 and Lab 3 Extra writeups (Unit 3, indexing and
database search). Each is provided as an SVG (the same file the Canvas page
uses) and a PNG (1760 px wide, 128 colours, for Google Docs). File stems match
the lab's own image names. The `fig_<subject>` figures are original drawings
computed from the lab's data with the reference solution. The
`fig_claytonsmith_<subject>` figures are schematic redrawings of figures and
tables in Clayton-Smith et al., *Am J Hum Genet* 89:675 (2011), set from the
lab's data files; the original paper figures are not published here.

| figure | lab | # | what it shows |
|---|---|---|---|
| `fig_claytonsmith_sanger` | Lab 3, Lab 3 Extra | 1, 4 | schematic of the Sanger traces of mother, individual 4 and father around KAT6B c.4069: one G peak in the parents, a G and a T in the child; after Fig. 1B |
| `fig_kat6b_gene` | Lab 3 | 2 | KAT6B in the lab's data: 18 exons across 207 kb of hg19 and the 14 published variants, with exon 18 enlarged |
| `fig_claytonsmith_domains` | Lab 3 | 3 | schematic of the 2,073-residue protein with the MYST domain and the paper's mutation labels in three places; after Fig. 1C |
| `fig_claytonsmith_variants` | Lab 3 | 4 | the variants of individuals 1 to 14 (coding change, protein change, exon, parents, comment), individuals 15 to 19 in one row; after Table 2 |
| `fig_claytonsmith_primers` | Lab 3 | 5 | the 22 primer pairs, 5' to 3', with the published product sizes; after supplemental Table S2 |
| `fig_suffix_tree` | Lab 3 | 6 | the suffix tree of ATAAATG$, leaves numbered from 0 |
| `fig_naive_steps` | Lab 3 | 7 | the first four insertions of the naive construction for ATAAATG$ |
| `fig_pcr` | Lab 3 | 8 | in-silico PCR of amplicon 15 (the exon of individual 3's mutation) with the paper's primers |
| `fig_repeats` | Lab 3 | 9 | repeats in the KAT6B region: the 58 bp longest repeat and the 28 bp Alu core seen 10 or more times, with the 44 primers |
| `fig_generalized` | Lab 3 | 10 | the generalized suffix tree of ATAG#TAGA$, nodes coloured red, blue and purple |
| `fig_claytonsmith_mice_feet` | Lab 3 | 11 | the two drawings below in one row of three boxed panels: heads (A), whole animals (B) and hind feet (C); after Fig. 2A-B and 2F |
| `fig_claytonsmith_mice` | Lab 3 (until 2026-11-26) | — | outline drawings of a Qkf gt/gt mouse and a control littermate, heads (A) and whole animals (B); after Fig. 2A-B |
| `fig_claytonsmith_feet` | Lab 3 (until 2026-11-26) | — | outline drawings of the hind feet of a Qkf gt/gt mouse and a control, digits I to V labelled; after Fig. 2F |
| `fig_unique_string` | Lab 3 | 12 | individual 4's exon 17–18 sequence against the reference: the shortest string found only in the patient, TAGGAG |
| `fig_complexity` | Lab 3 | 13 | linguistic complexity in 100 bp windows along exon 17 to exon 18, with the dip at c.4069 |
| `fig_dotplot` | Lab 3 | 14 | human against mouse KAT6B coding sequence, exact matches of 20 bp or more from k = 12 hits |
| `fig_claytonsmith_isoforms` | Lab 3 | 15 | the coding exons of three KAT6B isoforms to scale (2,073, 1,890 and 1,781 residues), exon 8 in red with the skipped part dashed; after Fig. 1D |
| `fig_claytonsmith_filtering` | Lab 3 Extra | 1 | variant counts for persons 1 to 4 at each filtering step, the three counts in KAT6B circled; after Table 1 |
| `fig_pigeonhole` | Lab 3 Extra | 2 | a read from individual 4 cut into three seeds for d = 2 |
| `fig_pileup` | Lab 3 Extra | 3 | read depth and disagreeing reads around the published sites of individuals 4 and 3 |

## lab4/

Page figures for the Lab 4 writeup (Unit 4, genome assembly). Each is provided
as an SVG (the same file the Canvas page uses) and a PNG (1760 px wide, 128
colours, for Google Docs). File stems match the lab's own image names. The
`fig_<subject>` figures are original drawings made from the lab's data with the
reference solution. The `fig_wu_<subject>` figures are simplified schematic
redrawings of figures in Wu et al., *Nature* 579:265 (2020), an open-access
article (CC BY 4.0); the paper's own figures are not published here.

| figure | lab | # | what it shows |
|---|---|---|---|
| `fig_wu_fig1_genomes` | Lab 4 | 1 | schematic of three coronavirus genomes to one scale (WHCV, bat SL-CoVZC45, SARS-CoV Tor2): the replicase gene 1a/1b, the spike gene S, and one box for the remaining genes; after Fig. 1 |
| `fig_genome` | Lab 4 | 2 | the genes of SARS-CoV-2 (NC_045512.2), the nine copies of the ACGAAC motif and the 33-base poly-A tail |
| `fig_reads` | Lab 4 | 3 | the simulated 150 bp reads over the start of the spike gene, with read depth below |
| `fig_overlap` | Lab 4 | 4 | four reads, each overlapping the next by 7 letters, merged into one string |
| `fig_overlap_graph` | Lab 4 | 5 | the overlap graph of the 7-mer reads of TAATGCCATGGGATGTTAC, with the overlaps the greedy layout accepts in red |
| `fig_debruijn` | Lab 4 | 6 | the de Bruijn graph of TAATGCCATGGGATGTT for k = 3 |
| `fig_repeat_tangle` | Lab 4 | 7 | a genome with two copies of a repeat R, and how the graph glues them into one path |
| `fig_kmer_experiment` | Lab 4 | 8 | the answer to Part C: contigs against k, and how many bases the Eulerian path is short of the reference, from the course's solution |
| `fig_wu_edfig3_coverage` | Lab 4 | 9 | schematic of read depth along the 29,903 bases of WHCV in 100-base steps, measured off the paper's figure, with its genome coverage (29,901 of 29,903 bases); after Extended Data Fig. 3 |

## lab5/

Page figures for the Lab 5 writeup (Unit 5, evolutionary trees: perfect
phylogeny and distance trees on a kidney tumor). Each is provided as an SVG
(the same file the Canvas page uses) and a PNG (1760 px wide, 128 colours, for
Google Docs). File stems match the lab's own image names. The `fig_<subject>`
figures are original drawings made for the lab. The `fig_<author>_<subject>`
figures are simplified schematic redrawings of figures in Gerlinger et al.,
*N Engl J Med* 366:883 (2012), Jamal-Hanjani et al., *N Engl J Med* 376:2109
(2017), Gawad, Koh and Quake, *PNAS* 111:17947 (2014) and Navin et al.,
*Nature* 472:90 (2011); the papers' own figures are not published here.
Figure 8 (`fig_tumor_tree`) is the answer to Part A, drawn with the
reference code; the lab's text prints the same tree.

| figure | lab | # | what it shows |
|---|---|---|---|
| `fig_gerlinger_fig2a_sites` | Lab 5 | 1 | schematic of where patient 1's samples were taken: the outline of the primary kidney tumor with regions R1 to R9 and their grades, and a torso with the perinephric metastasis (M1) and the chest-wall metastasis (M2a, M2b); after Gerlinger Fig. 2A |
| `fig_clonal_evolution` | Lab 5 | 2 | clonal evolution: a branching diagram of cells, coloured by lineage, feeding into a tumor |
| `fig_gerlinger_fig2b_heatmap` | Lab 5 | 3 | schematic of the 133 mutations by 12 samples of patient 1, dark where a mutation is present, with the four classes (ubiquitous, shared primary, shared metastasis, private) as colour bars and the driver genes labelled; drawn from the lab's table of Gerlinger Fig. 2B |
| `fig_matrix_tree` | Lab 5 | 4 | a 6 by 3 character table beside its perfect phylogeny, each character on one edge |
| `fig_three_gamete` | Lab 5 | 5 | two characters as sets of taxa: nested, disjoint and overlapping |
| `fig_sort_build` | Lab 5 | 6 | sorting three characters and building the tree one taxon at a time |
| `fig_gerlinger_fig2c_tree` | Lab 5 | 7 | schematic of the authors' tree of the tumor regions, branch lengths in mutations (measured off the paper's figure), with the branches where *VHL*, *SETD2*, *KDM5C* and *MTOR* were hit; after Gerlinger Fig. 2C |
| `fig_tumor_tree` | Lab 5 | 8 | patient 1's tree from the lab's data, drawn to scale: the trunk (36 mutations, *VHL*), the primary-tumor and metastasis branches with their driver mutations, and the private tips, branch lengths in mutations; the answer to Part A |
| `fig_trunk_branch` | Lab 5 | 9 | why the trunk matters for treatment: a drug against a trunk mutation reaches every tip, one against a branch mutation only that branch |
| `fig_mixture` | Lab 5 | 10 | a region holding two clones reports the union of their mutations, and that row makes the table inconsistent |
| `fig_tracerx_fig1b_sampling` | Lab 5 | 11 | schematic of multiregion sequencing in three steps: four sampled regions of one tumor, the mutations found in each, and the tree with a trunk (clonal) and branches (subclonal); after Jamal-Hanjani Fig. 1B |
| `fig_gawad_fig2_clones` | Lab 5 | 12 | schematic of single-cell sequencing for one leukemia: a heat map of cells by mutations grouped into three clones, with missed mutations, and the tree of the clones; the cells are illustrative; after Gawad Fig. 2 |
| `fig_tracerx_fig4_timing` | Lab 5 | 13 | schematic of how often each common driver gene is mutated on the trunk (clonal) and on a branch (subclonal) in adenocarcinoma and squamous-cell carcinoma of the lung, counts read from the paper's figure; after Jamal-Hanjani Fig. 4 |
| `fig_hamming_path` | Lab 5 | 14 | the tree path from R9 to M1 with its edge lengths added up |
| `fig_clock` | Lab 5 | 15 | an ultrametric tree, every tip at the same depth, beside a tree with tips at different depths |
| `fig_neighbors` | Lab 5 | 16 | a four-leaf tree in which the closest pair of leaves are not neighbors |
| `fig_navin_fig2b_nj` | Lab 5 | 17 | schematic of the neighbor-joining tree of 100 single cells from one breast tumor: normal cells and three clones, each leaf at its measured distance, branching inside the groups simplified; after Navin Fig. 2b |
| `fig_navin_fig3c_nj` | Lab 5 | 18 | schematic of the neighbor-joining tree of cells from a primary breast tumor (circles) and its liver metastasis (squares): the aneuploid cells of both sites on one branch; after Navin Fig. 3c |

## lab6/

Page figures for the Lab 6 writeup (Unit 6, clustering: k-means and
hierarchical clustering of yeast gene expression). Each is provided as an SVG
(the same file the Canvas page uses) and a PNG (1760 px wide, 128 colours, for
Google Docs); `fig_yeast_all_genes` and `fig_lloyd_distortion` are plots made
as PNG only. The `fig_<subject>` figures are original drawings made for the
lab. The `fig_<author>_<subject>` figures are simplified schematic redrawings
of figures in Perou et al., *Nature* 406:747 (2000), Eisen et al., *PNAS*
95:14863 (1998), Iyer et al., *Science* 283:83 (1999), Sørlie et al., *PNAS*
98:10869 (2001), Ahlqvist et al., *Lancet Diabetes Endocrinol* 6:361 (2018)
and Compeau & Pevzner, *Bioinformatics Algorithms*, Chapter 8; the originals
are not published here. The Compeau & Pevzner schematics are not traced: they
are drawn from the lab's own data by running the lab's reference code. Figure 2
of the lab (the chapter's opening illustration) is not here.

| figure | lab | # | what it shows |
|---|---|---|---|
| `fig_perou_fig3a_subtypes` | Lab 6 | 1 | schematic of the tree of 65 breast tumor samples: the branching traced from the paper's figure, the four groups the authors named (basal-like, ERBB2+, normal breast-like, luminal) as colours and bars, and brackets joining the 20 pairs taken from one tumor before and after chemotherapy; sample names left out; after Perou Fig. 3a |
| `fig_profile_point` | Lab 6 | 3 | a gene's seven values as a row of the table, a line over time and a point in seven dimensions |
| `fig_yeast_all_genes` | Lab 6 | 4 | the 230 yeast genes of the lab's data file as overlaid lines over the seven time points |
| `fig_compeau_fig8_4_ten_genes` | Lab 6 | 5 | ten yeast genes as a table and as lines: three that switch on after the diauxic shift, three that switch off and four that stay flat; values from the lab's data file; after Compeau & Pevzner Fig. 8.4 |
| `fig_compeau_fig8_9_outliers` | Lab 6 | 6 | three clumps and two outliers, clustered with three centers twice: by smallest average squared distance (one center in each clump) and by smallest largest distance (two centers on the outliers); computed, not traced; after Compeau & Pevzner Fig. 8.9 |
| `fig_compeau_fig8_12_lloyd` | Lab 6 | 7 | the Lloyd algorithm with k = 3 in six panels, alternating centers to clusters and clusters to centers until no point changes cluster; every panel computed by the lab's reference `lloyd`; after Compeau & Pevzner Fig. 8.12 |
| `fig_compeau_fig8_13_bad_start` | Lab 6 | 8 | five clumps with a bad choice of starting centers (none in clump 1, two in clump 3) and where the Lloyd algorithm stops: clumps 1 and 2 merged, clump 3 split; computed; after Compeau & Pevzner Fig. 8.13 |
| `fig_lloyd_distortion` | Lab 6 | 9 | distortion against iteration for the reference `lloyd` on the 230 yeast genes with k = 6 |
| `fig_ahlqvist_fig2_clusters` | Lab 6 | 10 | schematic of the five diabetes clusters (SAID, SIDD, SIRD, MOD, MARD) as box plots of five clustering variables (HbA1c, BMI, age at diagnosis, HOMA2-B, HOMA2-IR); medians, quartiles and whiskers measured off the paper's figure, outliers left out; after Ahlqvist Fig. 2 |
| `fig_compeau_fig8_22_toy` | Lab 6 | 11 | the ten TOY genes: their table, their distance matrix, the genes as points in three dimensions, and the tree hierarchical clustering builds (average distance); after Compeau & Pevzner Fig. 8.22 |
| `fig_compeau_fig8_24_merges` | Lab 6 | 12 | the first three merges on the TOY genes: the distance matrix before each merge with its smallest entry marked, and the tree after it; average distance, as in the lab's code; after Compeau & Pevzner Fig. 8.24 |
| `fig_compeau_fig8_23_cuts` | Lab 6 | 13 | the TOY tree cut at two heights: across four branches (four clusters) and across six (six clusters); after Compeau & Pevzner Fig. 8.23 |
| `fig_genes_or_samples` | Lab 6 | 14 | one table clustered two ways: a tree over its rows (genes) and a tree over its columns (samples) |
| `fig_eisen_fig1_serum` | Lab 6 | 15 | schematic of Eisen's display: a red and green heat map of genes by time (averaged into 105 rows), the top of the gene tree at its side, and the five labelled clusters A to E; after Eisen Fig. 1 |
| `fig_yeast_kmeans` | Lab 6 | 16 | answer plot Y1: the six k-means clusters of the 230 yeast genes |
| `fig_yeast_hierarchical` | Lab 6 | 17 | answer plot Y2: the six clusters from cutting the hierarchical tree |
| `fig_yeast_heatmap` | Lab 6 | 18 | the 230 yeast genes in tree order as a red and green heat map with the tree and the six clusters as a colour bar |
| `fig_iyer_fig2_clusters` | Lab 6 | 19 | schematic of the 517 serum-response genes: the heat map (averaged into 107 rows) with the ten clusters A to J as colour bars, and the average profile of each cluster on one common scale, traced from the paper's plots; after Iyer Fig. 2 |
| `fig_shape_vs_size` | Lab 6 | 20 | three profiles and their Euclidean and correlation distances: size and shape against shape alone |
| `fig_eisen_fig3_random` | Lab 6 | 21 | schematic of Eisen's test: the data as measured, the same data clustered, and three shuffled versions clustered the same way, each as a coarse red and green grid; after Eisen Fig. 3 |
| `fig_compeau_fig8_16_limits` | Lab 6 | 22 | three point sets where the Lloyd algorithm does not find the clusters the eye sees: long thin clusters, clusters that are not round, and sparse beside dense clusters; computed; after Compeau & Pevzner Fig. 8.16 |
| `fig_sorlie_fig1a_dendrogram` | Lab 6 | 23 | schematic of the tree of 85 breast samples with its six subtypes (basal-like, ERBB2+, normal breast-like, luminal C, B and A) as colours and bars; branching traced from the paper's figure, sample names left out; after Sørlie Fig. 1A |
| `fig_sorlie_fig3_survival` | Lab 6 | 24 | schematic of the survival curves by tumor subtype, (A) overall and (B) relapse-free, for 49 patients; steps read off the paper's figure by hand; after Sørlie Fig. 3 |

## unit5_notes/

Figures for the Unit 5 Handout. Each figure is provided as an SVG (the vector
source) and a PNG (1760 px wide, greyscale, for Google Docs). The examples are
the ones in the docstrings of Lab 5's `perfect_phylogeny.py` and `tree.py`.

| figure | what it shows |
|---|---|
| `table-and-tree` | a character table of three characters for the taxa cat, dog, elephant, mouse, rabbit and rat (a row is a character, a column a taxon), a perfect phylogeny for it with each character on one edge, and a table of two characters for the taxa A to D that has no perfect phylogeny |
| `sort-characters` | sorting the characters: a table of five characters with the number of 1s in each, the two that are dropped (one with a single 1, one a copy of another), and the three that are kept, most 1s first, with their new names 1, 2 and 3 |
| `sort-and-build` | sort and build on the sorted table: for each taxon, the characters it has and what its path adds to the tree; and the tree, with node 0 the root, node i for character i, and a leaf for each taxon |
| `nested-or-disjoint` | Unit 5 Handout Figure 2 (2.2): two characters i and j on the same six taxa as rows of a table and as sets of taxa, in three panels: nested (`001101`, `001100`; pairs 00, 10, 11), disjoint (`111000`, `000110`; pairs 00, 01, 10) and neither (`111000`, `100001`; all four pairs, incompatible) |
| `tree-dictionary` | Unit 5 Handout Figure A.1 (Appendix A.1): what a Lab 5 `Tree` holds. The tree of the `get_distances_from` docstring (leaves A, B, C, D, internal nodes 1 and 2, edge weights 11, 2, 4, 6, 7) beside its `neighbors` dictionary, in which every edge appears twice |
| `matrix-dictionary` | Unit 5 Handout Figure A.2 (Appendix A.3): what a Lab 5 `DistanceMatrix` holds. The path lengths between the leaves A, B and C of the tree of `tree-dictionary` as a matrix, beside the list `names` and the dictionary of dictionaries `distance` |
