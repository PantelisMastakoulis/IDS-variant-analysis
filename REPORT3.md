# Compact editors and the *IDS* variant spectrum: a smaller nuclease helps, a shifted window does not

**Pantelis Mastakoulis**\
National and Kapodistrian University of Athens\
December 2026

---

## Summary

Both preceding reports assume SpCas9. That is not a neutral assumption. An AAV vector holds about 5 kb including its ITRs, which is not enough for full-length SpCas9 together with its guide RNA, so an SpCas9 base editor cannot be delivered from a single vector. Two published routes around this both work by making the editor smaller: replacing SpCas9 with a smaller Cas9 ortholog, or replacing a domain of SpCas9 with the deaminase itself. This analysis asks what each does to the share of the *IDS* spectrum that can be corrected without changing the protein.

They do opposite things, and the compact orthologs win. eSaCas9-NNG, an engineered Staphylococcus aureus Cas9 recognising a relaxed NNG PAM, leaves 35 of the 395 variants correctable without changing the protein; evoCjCas9, an evolved variant of the smallest characterised Cas9 ortholog, leaves 33; SpCas9 leaves 10. That is 8.9% and 8.4% against 2.5%. The ceiling, an editor with no PAM requirement at all, is 65. So the compact orthologs reach a little over half of what is geometrically available and SpCas9 reaches about a sixth. For IDS the small enzyme is not a compromise made for the sake of delivery; it is the better editor, and it is the one that fits.

HNHx-ABE, which shrinks SpCas9 by replacing its HNH domain with the deaminase, moves the editing window from positions 4–8 to 7–14. That is a net loss. Under `NGG` it raises the number of adenine variants with a guide from 13 to 19 and lowers the number with a bystander-free guide from 5 to 1. The reason is separable: with no PAM requirement, the original 4–8 window and a shifted 7–11 window of the same width give the identical answer, 40 of 54, while the wider 7–14 gives 21. What costs is the width, not the shift.

---

## Rationale

The second report stated plainly what it had not modelled: "Only SpCas9 geometry was modelled. Editors built on other nucleases use different protospacer lengths and different windows, and were not considered." This report closes that gap.

The reason it matters is delivery. SpCas9 is 1,368 amino acids, and an AAV vector carries about 5 kb including its inverted terminal repeats — not enough for full-length SpCas9 together with its guide RNA [4]. An SpCas9 base editor therefore cannot be delivered from a single AAV. The usual answers are two vectors with an intein split, which requires both vectors to reach the same cell, or a delivery route other than AAV.

Two published strategies instead make the editor small enough to fit, and they approach the same problem from opposite ends. The first replaces SpCas9 with a smaller ortholog. CjCas9 is the smallest Cas9 characterised to date, but its canonical N3VRYAC PAM is so restrictive as to be almost unusable, and directed evolution produced evoCjCas9, which recognises N4AH and N5HA instead — sites ten times more frequent in the genome — and supports in vivo editing from single AAV vectors [4]. The same approach has been taken with Staphylococcus aureus Cas9, 1,053 amino acids and 3.2 kb of coding sequence, about 0.95 kb shorter than SpCas9, which has been packaged into a single AAV together with its guide and used to edit mouse liver. Its wild-type NNGRRT PAM is long enough to restrict the targeting range, and rational engineering produced eSaCas9-NNG, which recognises NNG while maintaining high target fidelity, with reported editing efficiencies comparable to those of SpG, SpRY and iGeoCas9 and lower off-target activity [6]. The second keeps SpCas9 and removes part of it: replacing the HNH nuclease domain with the deaminase brings the editor from 5.4 kb to below 4.4 kb, and because the HNH domain sterically constrains access to the single-stranded DNA, removing it shifts the editing window from positions 4–8 to 7–14 [5].

A smaller editor is usually discussed as a cost — something given up for the sake of delivery. Whether it is a cost depends on the gene. This report asks, for *IDS*: of the 85 chemically correctable variants, how many does each compact editor reach with a guide that leaves the protein unchanged, and how does that compare with SpCas9 and with the geometric ceiling?

---

## Methods

**What is inherited and what is new.** The dataset, the reference sequence and the set of 85 chemically correctable variants are those of the second report, unchanged: 395 pathogenic and likely pathogenic *IDS* variants from ClinVar [1], the *IDS* locus from GRCh38 with all 229 single-nucleotide positions verified against the reference base ClinVar reports, and the same assignment of each variant to an adenine [3] or a cytosine [2] editor and to a strand. Three things are varied here and nothing else: the PAM requirement, the length of the protospacer, and the positions of the editing window.

**PAM patterns.** `NGG` for SpCas9 as the reference. `NNNVRYAC` for wild-type CjCas9. For evoCjCas9, `NNNNAH` and `NNNNNHA`, with a variant counted as having a guide if any placement matches either pattern [4]. NNGRRT for wild-type SaCas9 and NNG for eSaCas9-NNG [6]. NNN throughout as the limit of an editor with no PAM requirement at all. The IUPAC codes were extended for this: H is A, C or T, and V is A, C or G. R, which both SaCas9 patterns use, was already defined.

**Protospacer length.** SpCas9 uses a 20-nucleotide spacer, SaCas9 a 21-nucleotide spacer and CjCas9 a 22-nucleotide spacer, each placing the PAM a different distance from the editing window. Every enzyme was run at its own reported spacer length, and both 20 and 22 were run for evoCjCas9 so that the effect of that choice is visible rather than assumed.

**Editing windows.** Positions 4 to 8 for a conventional adenine base editor [3]. Positions 7 to 14 for HNHx-ABE [5]. Positions 7 to 11 as a control — shifted like HNHx-ABE but of the same width as 4 to 8 — which separates the effect of moving the window from the effect of widening it. Changing the window changes two things at once: which placements of the protospacer put the target base inside it, and which positions count as bystanders. Both were allowed to change together.

**Scope of the window comparison.** HNHx-ABE is an adenine editor, so only the 54 variants requiring an adenine editor are in scope there. The comparison between enzymes uses all 85.

**How each variant was judged.** As in the second report. A guide is *bystander-free* when the window holds exactly one base of the edited type; it *leaves the protein unchanged* when every bystander it would edit is synonymous in its own codon; and it is *unassessable* when a bystander falls in an intron, or in a codon that does not fit inside the protospacer. Each variant is counted under the best of its guides.

**One correction to the code.** The function that rebuilds a codon from the protospacer contained a hard-coded bound of 20 instead of reading the protospacer length, which would have been wrong for the 21- and 22-nucleotide runs. It was corrected to read the length. At a length of 20 the correction changes nothing, and the SpCas9 row of the enzyme table below still gives 22, 5, 10 and 2 — the same values as the second report, now computed through the corrected function.

Analysis was done in Python 3.14, in the notebooks named at the end.

---

## Results

### Compact orthologs reach more of the spectrum than SpCas9

| Enzyme | Spacer | With a guide | Bystander-free | Protein unchanged | Not assessed |
|---|---:|---:|---:|---:|---:|
| SpCas9 (`NGG`) | 20 | 22 | 5 | 10 | 2 |
| SaCas9 wild-type (`NNGRRT`) | 21 | 10 | 6 | 8 | 1 |
| eSaCas9-NNG (`NNG`) | 21 | 62 | 27 | 35 | 5 |
| evoCjCas9 (`NNNNAH` or `NNNNNHA`) | 20 | 61 | 27 | 35 | 2 |
| evoCjCas9 (`NNNNAH` or `NNNNNHA`) | 22 | 56 | 23 | 33 | 1 |
| no PAM requirement (`NNN`) | 20 | 85 | 52 | 65 | 5 |

Each enzyme read at its own spacer length: eSaCas9-NNG leaves 35 of the 395 variants correctable without changing the protein, evoCjCas9 leaves 33, and SpCas9 leaves 10 — 8.9% and 8.4% of the reported spectrum against 2.5%. The geometric ceiling is 65. The two compact enzymes therefore reach a little over half of what is available to any guide design at all, and SpCas9 about a sixth.

It is worth being clear about where that gain comes from, because it is not the small size, and both orthologs make the point twice over. Wild-type CjCas9, run with its canonical NNNVRYAC PAM, finds a guide for three of the 85 variants and a bystander-free guide for none; its PAM is so restrictive that the enzyme is unusable here whatever its size. Wild-type SaCas9, with NNGRRT, finds a guide for ten and leaves eight protein-unchanged. Relaxing those two PAMs takes the same two enzymes to 33 and 35. Everything the engineered versions gain, they gain from broadened PAM compatibility; the small size comes along with it.

One observation I would not press. Wild-type SaCas9 finds a guide for only ten variants, but eight of those ten leave the protein unchanged, against ten of twenty-two for SpCas9. A PAM rare enough to be nearly unusable appears, when it does match, to land on unusually clean sequence. With ten observations this may be chance, and I report it as an observation rather than a result.

The comparison that matters is not against SpCas9 but against the PAM-relaxed SpCas9 variants of the second report, because those are what a laboratory would otherwise reach for. SpG (NG) leaves 31 variants protein-unchanged and SpRY (NRN) leaves 46. eSaCas9-NNG leaves 35 and evoCjCas9 33. The compact enzymes beat SpG and fall short of SpRY — and they are the only ones of the four that fit into a single vector. evoCjCas9 makes the point most sharply: it finds a guide for fewer variants than SpG does, 56 against 66, and yet reaches more of them cleanly, 23 bystander-free against 20 and 33 protein-unchanged against 31, with one variant unassessable rather than six.

Spacer length changes the numbers and not the conclusion. At 20 nucleotides evoCjCas9 gives 35 protein-unchanged variants and at 22 it gives 33. Both are more than three times the SpCas9 figure, so the choice does not decide anything here. The 22-nucleotide row is the one to quote.

### A shifted and widened window is a net loss

HNHx-ABE is an adenine editor, so this comparison runs on the 54 variants that require one.

| Window | Width | `NGG`: with a guide | `NGG`: bystander-free | no PAM: with a guide | no PAM: bystander-free |
|---|---:|---:|---:|---:|---:|
| 4–8 | 5 | 13 | 5 | 54 | 40 |
| 7–11 | 5 | 14 | 2 | 54 | 40 |
| 7–14 | 8 | 19 | 1 | 54 | 21 |

Under `NGG`, moving from the conventional 4–8 window to the 7–14 of HNHx-ABE raises the number of variants with a guide from 13 to 19, and lowers the number with a bystander-free guide from 5 to 1. The two columns move in opposite directions, and the second is the one that matters.

The mechanism is not mysterious. A wider window allows more placements of the protospacer, so more of them happen to have a valid PAM behind them — that is the first column rising. But a wider window also holds more bases of the edited type, so more of those placements carry a bystander — that is the second column falling. In *IDS* the second effect is much the larger.

One qualification. The 7–14 window is the one reported for the TadA7.10 version of the editor; variants built on the more active ABE8e deaminase have broader windows still, which would move these numbers further in the same direction rather than back.

### What costs is the width, not the shift

The 7–11 row is there to separate the two. It is shifted as far as HNHx-ABE's window but no wider than the conventional one. With no PAM requirement imposed, 4–8 and 7–11 give exactly the same answer: 40 of the 54. The wider 7–14 gives 21.

So once the PAM constraint is removed, where the window sits becomes invisible and only how wide it is matters. The position of the window has an effect at all only through the PAM, because the position fixes where the PAM must sit relative to the target base. Take the PAM away and the position stops being a variable.

This reproduces, by a different route, a conclusion the second report reached from a different pair of windows. There, 4–6 and 5–7 gave identical results across all 85 variants. Here, 4–8 and 7–11 give identical results across the 54 adenine variants — a shift of three positions rather than one, at a different width, on a different subset. The two agree.

---

## Limitations

**The editing windows of the compact base editors are assumed, not known.** Every row of the enzyme table uses the 4–8 window of a conventional adenine base editor built on SpCas9. I do not know the real window of a base editor built on evoCjCas9 or on eSaCas9-NNG, and this report itself shows that the window matters more than the PAM. If either window is wider than 4–8, the corresponding figures above are too high. This is the largest uncertainty here, and it is not a small one.

**The PAM patterns are reported recognition, not measured efficiency.** evoCjCas9 is described as primarily recognising `NNNNAH` and `NNNNNHA`; a guide counted here is a guide that exists, not a guide that has been shown to work at that site. The same applies to `NGG` for SpCas9 and to `NNG` for eSaCas9-NNG, so the comparison among them is consistent, but the absolute numbers are not editing rates.

**Specificity was not examined, and relaxing a PAM is not free.** An enzyme that recognises many more PAM sequences also has many more places in the genome where it could bind. Nothing here measures off-target activity, for any of these enzymes, so this report says which guides could be designed and not which would be safe. A gain in targeting scope has to be weighed against a loss in specificity that is not quantified here. eSaCas9-NNG is the partial exception, in that its authors report reduced off-target activity relative to SpG, SpRY and iGeoCas9 while recognising a relaxed PAM; that is their measurement and not mine, it was not made in IDS, and it does not change what this analysis can say.

**Coverage is not reach.** Fitting in a single AAV removes one obstacle to delivery and says nothing about the others. Whether a single vector reaches the tissues that matter in MPS II — brain, bone, cartilage, heart valve — is a separate question, and this report does not touch it.

**The chemistry is unchanged.** Everything here is computed inside the 85 variants that conventional adenine and cytosine editors can address. The transversion chemistries quantified in the first report were not combined with these geometries.

**The limitations of the second report carry over.** The model is geometric and not kinetic, with a hard-edged window; the reference sequence is used throughout rather than a patient's; bystanders are judged only at the level of the amino acid; and the dataset reflects what has been reported to ClinVar, with the stretch between c.419 and c.1180 unrepresented.

---

## Implication

Three reports now sit on the same dataset, and each removes an assumption from the one before. The first asked what the chemistry allows, and answered 21.5% for conventional adenine and cytosine editors, or 51.9% once transversion chemistries are admitted. The second asked what survives guide design, and answered 2.5% for an SpCas9 base editor as it exists, against a geometric ceiling of 16.5%. This one asks what survives a change of enzyme: one substitution moves the figure from 2.5% to 8.9%, with that ceiling of 16.5% still above it.

The non-obvious part is the direction. A compact editor is normally what you accept when AAV forces your hand — the thing you settle for. In *IDS* it is not a compromise at all. Two unrelated compact orthologs, engineered independently by different groups, are each small enough to be delivered from a single vector and each reach more than three times as much of the spectrum as the enzyme they replace.

This does not generalise to other genes and should not be asserted as if it did. Whether the compact editor wins in a given gene depends on where the PAM sites fall relative to the pathogenic positions, which is a property of that sequence. What does generalise is that the question is cheap to ask. Counting PAM sites and bystanders across a variant set costs nothing, can be done before any reagent is built, and can reverse the order in which the obvious candidates would otherwise be tried.

The argument of the earlier reports is unchanged and, if anything, sharpened. A per-variant strategy in *IDS* runs from 8.9% to 16.5% depending on how good the enzyme gets, against the whole reported spectrum for a strategy that does not care which variant a patient carries. Changing the enzyme improves the numerator and leaves the structure of the problem alone: the dispersion of the spectrum across 167 codons, and the 42.0% of it that is insertions and deletions.

One thing this report does change about that comparison. A mutation-agnostic strategy trades the variant problem for a cargo problem — a working copy of the gene, or a recombinase and its donor, has to be delivered too, and that is a larger cargo than a base editor rather than a smaller one. The first report claimed coverage and said nothing about delivery. This report shows that delivery has a measurable cost on the editing side and does not size it on the insertion side. That is the next thing to look at.

---

## References

1. Landrum MJ, Lee JM, Benson M, Brown GR, Chao C, Chitipiralla S, et al. ClinVar: improving access to variant interpretations and supporting evidence. *Nucleic Acids Research* 2018;46(D1):D1062–D1067. doi:10.1093/nar/gkx1153

2. Komor AC, Kim YB, Packer MS, Zuris JA, Liu DR. Programmable editing of a target base in genomic DNA without double-stranded DNA cleavage. *Nature* 2016;533(7603):420–424. doi:10.1038/nature17946

3. Gaudelli NM, Komor AC, Rees HA, Packer MS, Badran AH, Bryson DI, Liu DR. Programmable base editing of A•T to G•C in genomic DNA without DNA cleavage. *Nature* 2017;551(7681):464–471. doi:10.1038/nature24644

4. Schmidheini L, Mathis N, Marquart KF, Rothgangl T, Kissling L, Böck D, Chanez C, Wang JP, Jinek M, Schwank G. Continuous directed evolution of a compact CjCas9 variant with broad PAM compatibility. *Nature Chemical Biology* 2024;20(3):333–343. doi:10.1038/s41589-023-01427-x

5. Villiger L, Schmidheini L, Mathis N, Rothgangl T, Marquart K, Schwank G. Replacing the SpCas9 HNH domain by deaminases generates compact base editors with an alternative targeting scope. *Molecular Therapy: Nucleic Acids* 2021;26:502–510. doi:10.1016/j.omtn.2021.08.025

6. Omura SN, Nakagawa R, Kajimoto S, Okazaki S, Ishiguro S, Mori H, Onishi K, Kashiwakura Y, Hiramoto T, Horinaka K, Tanaka M, Hirano H, Jividen K, Yamashita K, Tsai SQ, Yachie N, Ohmori T, Nishimasu H, Nureki O. Engineering a compact high-fidelity *Staphylococcus aureus* Cas9 variant with broader targeting range and mechanistic insights into its activation. *Nature Communications* 2026;17:3584. doi:10.1038/s41467-026-71626-2

---

## Data and code availability

Repository: https://github.com/PantelisMastakoulis/IDS-variant-analysis \
Source data: ClinVar, accessed 2 October 2026; reference sequence from GRCh38 via the UCSC Genome Browser.\
Analysis code: `02_pam_accessibility.ipynb`, `04_pam_consequences.ipynb`\
Preceding reports: `REPORT.md`, `REPORT2.md`