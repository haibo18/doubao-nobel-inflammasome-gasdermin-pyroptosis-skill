# Inflammasome Assembly and the Gasdermin-D Pyroptotic Pore (Nobel Physiology or Medicine-track Candidate)

- **Date**: 2026-12-13 08:10 (Asia/Shanghai)
- **Field**: Physiology or Medicine (innate immunity, inflammasome, inflammatory
  caspase-1/4/5/11, gasdermin D pore, pyroptosis)
- **Status**: Open — formal statement, NOT proved (open-problem placeholder, proof unfinished)
- **License**: Apache-2.0

> Honesty boundary: the "candidate" label here is a topic judgment based on public
> heat and influence. It is **not an award prediction and not original research**.
> The cloud has no Lean toolchain or Mathlib cache, so `lake build` is not
> guaranteed; `sorry` is not a completed proof. This repository is an immunology
> and cell-death research dossier and does not offer a single provable
> mathematical theorem; the Lean scaffold is kept for repository consistency
> only and is neither compiled nor verified in the cloud.

## 1. Background

Interleukin-1beta (IL-1beta) is a key pro-inflammatory cytokine driving fever,
acute inflammation and autoinflammatory disease, but it is synthesized as an
inactive pro-form (pro-IL-1beta) and must be cleaved by the inflammatory
protease caspase-1 to mature and be released. For a long time it was unclear how
caspase-1 is assembled and activated in the cytosol. The innate immune system
senses pathogen-associated molecular patterns (PAMPs) and endogenous danger
signals (DAMPs) through cytosolic pattern-recognition receptors, but the concept
linking "signal recognition — caspase-1 activation — IL-1beta maturation —
cell death" into one molecular platform was only proposed in 2002.

In 2002, Jurg Tschopp's team at the University of Lausanne described an
inducible high-molecular-weight complex containing NALP1 (now NLRP1), the
adaptor ASC (PYCARD), caspase-1 and caspase-5, and named it the
**inflammasome**, proposing it as the molecular platform that activates
inflammatory caspases and processes pro-IL-1beta. Multiple sensor inflammasomes
(NLRP3, NLRC4, AIM2) were discovered afterwards.

Yet how inflammasome activation leads to lytic cell death (later termed
pyroptosis) remained unresolved for more than a decade. In 2015, two independent
groups, using a forward genetic screen and a genome-wide CRISPR-Cas9 screen,
concurrently identified the orphan protein **Gasdermin D (GSDMD)** as the direct
substrate of inflammatory caspases: after caspase-1/4/5/11 cleaves GSDMD, its
N-terminal domain is released from intramolecular autoinhibition, inserts into
the membrane and oligomerizes into pores that execute pyroptosis and provide a
channel for IL-1beta release. This finding redefined pyroptosis as
gasdermin-mediated programmed necrosis.

## 2. Core Topic (Immunology / Cell-Death Dossier Frame, Not a Provable Theorem)

This dossier tracks two linked lines: first, how the inflammasome, a
"sensor — adaptor ASC — pro-caspase-1" assembly platform, oligomerizes through
homotypic PYD/CARD interactions, activates caspase-1 and matures IL-1beta/IL-18;
second, how, after inflammatory caspases cleave GSDMD, the N-terminal gasdermin
domain assembles into membrane pores, executes pyroptosis and mediates IL-1beta
release. The topic belongs to innate immunity and regulated cell death and does
not offer a provable mathematical theorem.

## 3. Landmark Papers and Evidence (per official and public sources)

- **2002 Naming the inflammasome**: Martinon F., Burns K., Tschopp J.,
  *Molecular Cell* 10(2):417-426, "The inflammasome: a molecular platform
  triggering activation of inflammatory caspases and processing of proIL-beta."
  In cell-free and THP-1 systems the authors showed the NALP1/ASC/caspase-1
  complex is required for caspase-1 activation and pro-IL-1beta maturation,
  coined "inflammasome," and linked it to periodic fever syndromes (NLRP3
  mutations).
- **2004 Physiological validation and NLRP3**: Tschopp's team reported that
  NLRP3, associated with autoinflammatory mutations, also forms an inflammasome
  with ASC, cardinal and caspase-1; Dixit's group generated Asc and Nlrc4
  (Ipaf) knockout mice and showed that IL-1beta/IL-18 maturation and
  caspase-1-dependent cell death are impaired, establishing the physiological
  role of the inflammasome in infection and danger responses.
- **2015 Independent GSDMD discovery (Shao group)**: Shi J., Zhao Y., Wang K.,
  ..., Shao F., *Nature* 526:660-665 (DOI 10.1038/nature15514, online
  2015-09-16). A genome-wide CRISPR-Cas9 screen for caspase-11- and
  caspase-1-dependent pyroptosis identified GSDMD as the required substrate;
  caspase-1 and caspase-4/5/11 specifically cleave the linker between the GSDMD
  N/C domains, releasing the intrinsically pyroptotic gasdermin-N fragment.
- **2015 Independent GSDMD discovery (Dixit group)**: Kayagaki N., ..., Dixit
  V.M., *Nature* 526:666-671 (DOI 10.1038/nature15541). An ENU forward genetic
  screen in mice mapped the Gsdmd mutation, showing that caspase-11 cleaves
  GSDMD to mediate non-canonical inflammasome (cytosolic LPS) signaling and
  pyroptosis.
- **Pore mechanism**: GSDMD is cleaved into an approximately 31 kDa N-terminal
  fragment and an approximately 22 kDa C-terminal fragment; the N fragment binds
  phosphoinositides and cardiolipin on the inner leaflet, inserts from the
  cytosolic side and oligomerizes into regular pores of about 10-16 nm inner
  diameter (16-mer), large enough for mature IL-1beta (about 4.5 nm) and
  caspase-1 (about 7.5 nm) to pass. In 2016 Liu et al. (Wu/Lieberman) and Ding
  et al. (Shao) resolved the gasdermin pore by electron microscopy and the
  high-resolution autoinhibition crystal structure, respectively.
- **Non-canonical pathway**: human caspase-4/5 (murine orthologue caspase-11)
  directly binds cytosolic Gram-negative LPS; after activation it cleaves
  GSDMD, triggering pyroptosis, NLRP3 activation and endotoxic shock.
- **Disease and translation**: NLRP3-mutation cryopyrin-associated periodic
  syndromes (CAPS), gout urate crystals and familial Mediterranean fever are
  characterized by excessive IL-1beta production; the IL-1 receptor antagonist
  (anakinra) and anti-IL-1beta antibody (canakinumab) are already used in the
  clinic. The GSDMD pore is a new intervention target in sepsis, enteritis and
  tumor immunity, and pyroptosis can also elicit potent anti-tumor immunity.

## 4. People and Institutions

- **Jurg Tschopp** (born 1951-07-05 in Liestal, Switzerland; died 2011-03-22 of
  a heart attack while hiking in the Swiss Alps): Swiss biochemist, Ph.D. in
  biophysics at the University of Basel Biozentrum (1979), postdoc with
  Mueller-Eberhard at Scripps (elucidating the complement C9 polymer pore and
  the perforin/granzyme mechanism), joined the Department of Biochemistry at the
  University of Lausanne in 1982, full professor from 1990, co-director from
  2003, founded the Lausanne Institute of Arthritis Research in 2009. His team
  named the inflammasome in 2002.
- **Feng Shao** (born 1972, Huai'an, Jiangsu): Investigator and Deputy Director
  for Academic Affairs at the National Institute of Biological Sciences (NIBS),
  Beijing, Endowed Chair Professor at Tsinghua University since 2020; B.Sc.
  applied chemistry Peking University (1996), M.Sc. Institute of Biophysics CAS
  (1999), Ph.D. biochemistry University of Michigan (2003), Damon Runyon
  postdoc Harvard Medical School, returned to China to build his lab in 2005.
  Academician of the Chinese Academy of Sciences, Leopoldina member, EMBO
  associate member, Fellow of the American Academy of Microbiology; in 2015 he
  and the Dixit group independently identified GSDMD and established the
  gasdermin family as membrane-pore-forming proteins, redefining pyroptosis.
- **Vishva M. Dixit and Nobuhiko Kayagaki** (Genentech, San Francisco): used an
  ENU forward genetic screen to independently identify GSDMD as the
  caspase-11/pyroptosis substrate; Dixit also contributed to apoptotic caspases
  and necroptosis (RIPK).

## 5. Recognition (Non-Nobel)

- Feng Shao received the 2013 inaugural HHMI International Early Career Award,
  the 2019 Future Science Prize (Life Sciences), the 2022 William B. Coley Award
  for Distinguished Research in Basic and Tumor Immunology, the Protein Society
  Irving Sigal Young Investigator Award, the Qiushi Outstanding Scientist Award
  (2019), the Ho Leung Ho Lee Science and Technology Progress Award (2016), and
  the 2022 Tan Kah Kee Science Award (Life Sciences); the work was selected
  among the 20 landmark immunology discoveries of the past 20 years by Nature
  Immunology Reviews (2021).
- As of this repository, the inflammasome/pyroptosis core direction and the
  people above have **not yet received the Nobel Prize in Physiology or
  Medicine**; this round found no Gairdner, Lasker, Breakthrough Prize or
  Clarivate Citation Laureate endorsement. Selection rests on public influence
  and clinical-translational importance, stated honestly under limitations.

## 6. Expected Contribution

- Provides a traceable innate-immunity dossier for the Medicine track: the 2002
  Tschopp naming of the inflammasome, the 2015 independent GSDMD discoveries
  by Shao and Dixit, the gasdermin-N pore mechanism, the non-canonical
  caspase-4/5/11-LPS pathway, and autoinflammatory and tumor-immunity
  translation, with verifiable years, journals and co-authors;
- Displays the modern "cytosolic danger-sensing platform assembly — inflammatory
  caspase cleavage — gasdermin pore — IL-1beta release" paradigm of innate
  immunity and regulated necrosis, clearly distinguished from the awarded Toll
  receptor innate immunity (2011), apoptosis (2002) and autophagy (2016);
- Supplies a factual baseline for comparative study of targets in
  autoinflammatory disease, sepsis, enteritis and anti-tumor pyroptotic immunity.

## 7. Limitations and Risks

- The "candidate" label is a public-heat/influence judgment, not an award
  prediction; the prize is awarded by the Nobel Assembly at Karolinska Institutet,
  Tschopp died in 2011, and this round found no recent Gairdner/Lasker/Breakthrough/
  Citation-Laureate endorsement, so the prospect is uncertain;
- This is experimental immunology and cell-death biology, offering no formalized
  mathematical proposition; `candidateStatement` is a placeholder `True`, `sorry`
  is an unfinished proof, and the cloud has no Lean toolchain or Mathlib cache,
  so `lake build` is not guaranteed;
- Upstream regulation of inflammasome activation, the fine assembly of the GSDMD
  pore and its antagonism by ESCRT-III membrane repair, and the double-edged
  effect of pyroptosis across tissues remain under study; selective GSDMD
  inhibitors are not yet mature in druggability and safety;
- Delimitation from awarded work: 2026 optogenetics (Deisseroth/Hegemann/Nagel),
  2025 peripheral immune tolerance/Treg (Brunkow/Ramsdell/Sakaguchi), 2024
  microRNA (Ambros/Ruvkun), 2023 mRNA, 2018 immune checkpoint, 2011 Toll-receptor
  innate immunity (Beutler/Hoffmann/Steinman), 2002 apoptosis and 2016 autophagy
  are all awarded; this topic complements, without duplicating, the already
  covered cGAS-STING (cytosolic DNA to type-I interferon), Th17/IL-17,
  anti-TNF and JAK-STAT pathways.

## 8. References (Key Sources, Traceable)

1. Martinon F., Burns K., Tschopp J. 2002 *Molecular Cell* 10(2):417-426
   (naming the inflammasome, NLRP1/ASC/caspase-1 platform); memorial review
   Nature Cell Death Differ. (in memory of Jurg Tschopp):
   http://www.nature.com/articles/cdd2011159.pdf
2. Shi J., Zhao Y., Wang K., ..., Shao F. 2015 *Nature* 526:660-665,
   DOI 10.1038/nature15514 (CRISPR screen identifies GSDMD as the pyroptosis
   executioner): https://www.nature.com/articles/nature15514
3. Kayagaki N., ..., Dixit V.M. 2015 *Nature* 526:666-671,
   DOI 10.1038/nature15541 (ENU screen, caspase-11 cleavage of GSDMD in
   non-canonical inflammasome signaling): https://www.nature.com/articles/nature15541
4. NIBS Shao lab news, 2015-09-16, "Decoding the key molecular mechanism of
   inflammatory necrosis (pyroptosis)": http://www.nibs.ac.cn/newsshow.php?cid=4&id=1521
5. Institute of Biophysics CAS, Wang Da-Cheng group with NIBS: GSDMA3
   high-resolution structure and 16-mer pore (2016):
   http://www.ibp.cas.cn/jz/2016kyjz/202411/t20241104_7421493.html
6. Tan Kah Kee Science Award Foundation: Feng Shao 2022 Life Sciences Prize
   (cytosolic LPS receptors and GSDMD discovery, gasdermin membrane pore):
   https://tsaf.cas.cn/ljhjqk/cjgkxj/asj/2022/202212/t20221201_4955062.html
7. *Science* 2011 Jurg Tschopp (1951-2011) obituary:
   https://www.science.org/doi/full/10.1126/science.1207046
8. The Nobel Foundation 2025 Physiology or Medicine press release (peripheral immune
   tolerance/Treg, delimitation reference):
   https://www.nobelprize.org/prizes/medicine/2025/press-release/

## 9. Repository Structure

```
doubao-nobel-inflammasome-gasdermin-pyroptosis-skill/
├── README.md          # Chinese abstract (this file's counterpart)
├── README.en.md      # English abstract (section-by-section aligned)
├── Topic.lean        # Lean 4 open-problem stub (namespace NobelDaily; sorry unfinished)
├── lakefile.toml     # lake config, defaultTargets and lean_lib named NobelDaily
├── lean-toolchain    # leanprover/lean4:v4.37.0-rc1
├── .gitignore        # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md      # 0.1.0 initial entry (bilingual)
```

## 10. License

This repository is released under Apache-2.0. The factual dossier is for
research reference only and constitutes no policy claim or endorsement of any
institution.
