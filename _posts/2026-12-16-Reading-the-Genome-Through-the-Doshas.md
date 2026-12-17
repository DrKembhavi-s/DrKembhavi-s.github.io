---
layout: post
title: "Reading the Genome Through the Doshas: What two decades of Ayurgenomics have shown, what they have not, and what we in Ayurveda must now do ourselves"
date: 2026-12-16 09:00:00 +0530
categories: [Research]
author: "Dr Aakash Kembhavi"
---

![Image 1](/assets/images/posts/DNA to Ancient Wisdom_ A Golden Bridge.png)

**Reading the Genome Through the Doshas**

**What two decades of Ayurgenomics have shown, what they have not, and what we in Ayurveda must now do ourselves**

**Dr. Aakash Kembhavi**

MD (Ayu-Shalya), PGDMLS, MS (Counseling & Psychotherapy) | Academician, Clinician & Researcher | Chief Editor, International Journal of Ayurveda

**The Thinking Vaidya - Ayurveda Unfiltered**

**Disclaimer:** The views expressed in this article are my personal opinions as an academician, clinician and researcher. They do not represent the views of any institution, journal or organisation I am or have been associated with. This article is meant for education and academic discussion and is not medical advice. In the interest of transparency, integrity and honesty, I disclose that this article was developed in collaboration with AI tools, which assisted with research, structuring and drafting. The idea, the critical perspective and the final views and conclusions are entirely my own. Nothing here is a criticism of any individual researcher; it is an analysis of methods and of how our community reads them.

# 1. Why this article

A post doing the rounds on social media this week opens with a striking contrast. Modern medicine lists more than twelve thousand rare diseases, and families wait years for a name. Charaka, it says, told us how to read diseases that the texts do not name. Then it walks the reader through two new papers from Prof. Mitali Mukerji's group at IIT Jodhpur that map the classical Nanatmaja Vikaras onto the language of modern genetics, and it ends with a line that many of us will forward with pride: Ayurveda and genomics now share a testable vocabulary.

I read the post, then I read the papers. The work is serious, careful in many places, and comes from a group that has done more than anyone else to bring Ayurveda into conversation with genomics. That is exactly why it deserves to be read properly, not just celebrated. Celebration costs nothing. Understanding costs effort. And if we in the Ayurveda fraternity only celebrate, we will end up doing what we have done too often: pointing at someone else's laboratory and saying "See, Ayurveda knew it all", while generating no evidence of our own.

This article has three aims. First, to give Ayurveda students, teachers and clinicians a working vocabulary of genomics and phenotypes, so that we can read such papers ourselves. Second, to summarise what Prof. Mukerji's group and a few parallel teams have actually studied over nearly two decades, and what each study does and does not show. Third, to mark clearly where interpretation should stop, which fallacies and biases tempt us beyond that point, and what we must now do to take this work forward.

# 2. A short primer: genes, phenotypes and the words in these papers

You cannot judge a study whose vocabulary you do not understand. Here are the terms that recur in Ayurgenomics papers, explained as plainly as I can.

## Genome, gene and variant

The **genome** is the complete set of DNA instructions in a cell, about three billion letters long. A **gene** is a stretch of that DNA that codes for a protein or a functional RNA. Humans have roughly twenty thousand protein-coding genes. A **variant** is a place where one person's DNA differs from another's. The commonest kind is a single-letter change called an **SNP** (single nucleotide polymorphism). Your particular set of letters at a variant is your **genotype**.

## Phenotype and endophenotype

A **phenotype** is anything observable about an organism: height, skin texture, blood pressure, a seizure, a liver enzyme level. Genotype is what is written; phenotype is what shows. Between the two lie environment, diet, age, habit and chance. An **endophenotype** is an intermediate, measurable trait that sits closer to biology than the outward disease, such as a clotting time or an enzyme activity. Much of Ayurgenomics argues that Prakriti behaves like a bundle of such intermediate traits.

For an Ayurveda reader, the closest analogy is Linga, the observable sign. Classical diagnosis works almost entirely at the level of phenotype: Rupa, Purvarupa, Upashaya. Genomics works at the level of genotype and molecular mechanism. The two meet only if someone builds a careful bridge, and the bridge is where all the questions lie.

## Gene expression

Every cell carries the same genome, but cells switch genes on and off. Measuring how much RNA a gene produces in a tissue (often blood) is called **gene expression** analysis. Expression changes with time of day, food, infection and stress, so it is a snapshot, not a fixed identity.

## GWAS and association

A **genome-wide association study (GWAS)** compares hundreds of thousands of variants between two or more groups to find variants that are more frequent in one group. A GWAS finds **association**, not causation. Because so many variants are tested, a strict correction for multiple testing is essential; otherwise chance alone produces "significant" hits.

## Ontology and the Human Phenotype Ontology

An **ontology** is a controlled, structured dictionary in which every term has a definition and a defined relation to other terms. The **Human Phenotype Ontology (HPO)**, launched in 2008, is the standard dictionary for describing abnormal features in human disease, from "short stature" to "seizure" to "ptosis". Every rare disease in its database is annotated with the HPO terms that describe it. This is what allows computers to compare diseases by their features. In the rare-disease papers, HPO is the shared language into which the Nanatmaja Vikaras were translated.

## Clustering and enrichment

**Clustering** is a family of computer methods that group items by similarity without being told the groups in advance. The **Expectation-Maximisation (EM)** algorithm used in the second rare-disease paper assumes the data are a mixture of a few underlying groups and estimates the probability that each item belongs to each group. **Enrichment analysis** asks whether a list of genes contains more members of a known biological category (say, ciliary genes or immune genes) than would be expected by chance. The answer depends heavily on what you compare against, called the background, and on correction for multiple testing.

## Inter-rater agreement

When two or more experts label the same items, we measure how often they agree beyond chance. Cohen's kappa and **Gwet's AC1** are common measures. High agreement tells us the raters are consistent with each other. It does not tell us they are correct. Two people trained in the same school can agree perfectly and still share the same error.

# 3. Two decades of Ayurgenomics: what has been studied

Prof. Mukerji, working first at CSIR-IGIB in Delhi with Dr. Bhavana Prasher and later at IIT Jodhpur, coined and developed the field now called Ayurgenomics. Alongside, other groups, notably at CSIR-CCMB Hyderabad and Manipal, ran parallel studies. The table below is not exhaustive, but it covers the landmark papers that are cited most often in our community.

| **Year** | **Study (journal)** | **What was done** | **What it shows** |
| --- | --- | --- | --- |
| 2008 | Prasher et al., Journal of Translational Medicine | Healthy individuals of extreme Vata, Pitta and Kapha Prakriti compared for routine biochemistry and genome-wide expression | Biochemical and gene expression differences between extreme Prakriti groups; differentially expressed genes fall in core processes including immune pathways |
| 2010 | Aggarwal et al., PNAS | Followed up EGLN1, an oxygen-sensing gene among those differing between Prakriti types, in high- and low-altitude populations | A genotype more frequent in Kapha types was linked to high-altitude pulmonary oedema risk; first widely noticed Ayurgenomics paper |
| 2011 | Ghodke, Joshi, Patwardhan, eCAM (Pune group) | CYP2C19 drug-metabolism genotypes compared across Prakriti | Correlations between metaboliser status and Prakriti; small sample, hypothesis-generating |
| 2015 | Aggarwal et al., Journal of Translational Medicine | Interaction of EGLN1 and VWF variants; mouse experiments for functional link | Combined genetic effects on clotting tendency in hypoxia; includes animal validation |
| 2015 | Govindaraj et al., Scientific Reports (CCMB/Manipal group) | Genome-wide SNP analysis of 262 men selected from 3,416 screened for extreme Prakriti | A set of SNPs separated the three groups; PGM1 linked to Pitta features |
| 2016 | Prasher, Gibson, Mukerji, Journal of Genetics | Review and synthesis of the Trisutra-Ayurgenomics framework | Proposes EGLN1 as a possible molecular correlate of Tridosha; conceptual |
| 2016 onwards | TRISUTRA Ayurgenomics consortium | Multi-cohort Prakriti assessment in several thousand individuals with sample repositories | Infrastructure and protocols for Prakriti phenotyping |
| 2018 | Chauhan et al., Frontiers in Microbiology | Gut microbiome in extreme Prakriti from a rural western Indian cohort | Broadly similar microbiome across Prakriti with some differentially abundant taxa |
| 2022 | J Ayurveda Integr Med | Rheumatoid arthritis cohort stratified by Prakriti before GWAS | Prakriti-specific genetic associations of larger effect; argues stratification sharpens GWAS |
| 2023 | Mukerji, Cambridge Prisms: Precision Medicine | Perspective on Ayurgenomics in integrative and precision medicine | Calls for an integrative platform and formal cross-referral; conceptual |
| 2025 | Jangir et al., Research Square preprint (now reportedly in JAIM) | 140 Nanatmaja Vikaras mapped onto HPO; rare diseases re-annotated by dosha | 128 of 140 mapped to 199 HPO terms; about 7,200 rare diseases carry at least one such feature |
| 2024 to 2026 | Joshi et al., bioRxiv preprint | Rare diseases represented by their V/P/K feature profiles and clustered with EM; gene sets of clusters analysed | Six clusters; a Kapha-labelled cluster rich in ciliary genes; candidate under-recognised ciliopathies proposed |

Two things stand out from this list. The first is persistence: this is a sustained programme, not a one-off headline. The second is its shape. Almost every study begins with an Ayurvedic phenotype, usually Prakriti assessed by expert physicians, sometimes supported by software, and then looks for molecular differences between the groups. The Ayurvedic side supplies the labels; the genomic side supplies the measurement. The strength of every conclusion therefore depends on how good, how reproducible and how independent those labels are. Hold on to that point; we will return to it.

# 4. The rare-disease papers in plain language

Charaka devotes a passage of Sutra Sthana (18.44 to 47) to diseases the texts do not name. The physician, he says, need not be ashamed of not knowing a disease's name, because no fixed naming exists for all disorders. One and the same vitiated dosha, depending on its causes and the site it reaches, produces many diseases. So the physician should understand the nature of the disorder (prakriti, in the sense of the doshas involved), its site (adhishthana) and its specific causation (samutthana), and then treat.

*vikāranāmākuśalo na jihrīyāt kadācana | na hi sarvavikārāṇāṃ nāmato'sti dhruvā sthitiḥ || (Ca. Su. 18.44)*

The Nanatmaja Vikaras of Sutra Sthana 20 are the disorders said to arise from a single dosha alone: eighty of Vata, forty of Pitta and twenty of Kapha. They are, in effect, the most dosha-specific signs in the classical repertoire.

**The first paper** asked whether these 140 classical descriptions can be expressed in HPO's terms. After an exercise meant to preserve the meaning of the Sanskrit, 128 of the 140 were matched to 199 HPO terms, and about 7,200 rare diseases in the HPO database turned out to carry at least one of those features. The authors then read three rare diseases, including Alström syndrome and myotonic dystrophy, through a dosha lens, and suggest the approach could support diagnosis and palliative care in Ayurveda settings.

**The second paper** went further. Experts labelled each HPO term, not just the Nanatmaja ones, as Vata, Pitta or Kapha. Every rare disease could then be described as a percentage profile of V, P and K features. The EM algorithm grouped 7,135 such diseases into six clusters, which were named by their dominant dosha. The genes behind each cluster were then examined. The Vata-heavy cluster was rich in genes of embryonic and skeletal development; Pitta clusters in immune and inflammatory genes; and a Kapha-labelled cluster of 254 diseases in genes of the primary cilium, the small antenna-like structure on most cells. From this, the authors propose that some diseases not currently classed as ciliopathies may deserve a second look.

To their credit, the authors and even the social media post acknowledge the key limits: the dosha labels come from human experts, reading the clusters as Vata, Pitta and Kapha is an interpretation, and no patient was tested and no cure is claimed.

# 5. What this work legitimately establishes

Before marking limits, let us be fair about what has been achieved.

- **A translation layer now exists.** Classical sign descriptions have been put into a standard, machine-readable vocabulary used worldwide. Anyone can now ask structured questions of Ayurvedic phenotypes. This is genuine infrastructure.
- **Ayurvedic phenotyping can be treated as data.** The Prakriti studies show that expert-assessed constitutional groups are not random noise; they track measurable biochemical, expression and genetic differences in the cohorts studied.
- **Stratification is a reasonable hypothesis.** The EGLN1 and rheumatoid arthritis work suggest that dividing people by Ayurvedic phenotype before genetic analysis may reveal effects that are diluted in mixed groups. That is a respectable, testable idea in precision medicine.
- **Some animal and functional work exists.** The EGLN1 to VWF link was taken into a mouse model, which moves beyond pure correlation for that specific pathway.
- **New hypotheses are on the table.** Candidate ciliopathies and the clustering of rare diseases by feature profiles are hypotheses geneticists can now test.

This is a substantial contribution. It is a beginning. It is not a proof that Ayurveda's model of the body is confirmed at the molecular level.

# 6. Where we must draw the line

The gap between what a paper shows and what we claim it shows is where fallacies live. Here are the ones I see most often when Ayurgenomics findings travel from journal to WhatsApp, along with a few that apply to the studies themselves.

## Circular reasoning: labels in, labels out

In the second rare-disease paper, the input to the clustering algorithm was each disease's V/P/K profile, built from expert labels. The algorithm did not discover doshas in raw genetic or clinical data; it was given doshas and grouped diseases by them. So when a "Vata-dominant cluster" appears, that was built into the design. Likewise, the "sanity checks" reported, bleeding disorders skewing Pitta and ataxias skewing Vata, follow directly from experts having labelled bleeding as Pitta and incoordination as Vata. These checks confirm that the labelling was internally consistent. They cannot confirm that Ayurveda is right, because the answer was supplied with the question.

## Ignoring the base rate

When experts labelled all HPO terms, about 82 per cent were classed as Vata, 11 per cent as Pitta and 7 per cent as Kapha. With such a lopsided starting point, findings like "78 of 80 Vata disorders found counterparts" or "Vata dominates rare diseases" are close to inevitable. It also fits the texts, since Vata already has the largest Nanatmaja list. A result that could hardly have come out otherwise is weak evidence, however impressive the number looks.

## Agreement is not validity

Near-perfect inter-rater agreement (Gwet's AC1 of 0.92) tells us the raters labelled consistently. It does not tell us the labels are biologically true. Raters trained in the same institutions, using the same texts and discussing difficult items together, can agree very well and still share the same systematic bias. We also need to know how many raters there were, whether they worked independently, whether they were blinded to the diseases' known genetics, and whether a different group of vaidyas from another tradition would produce the same labels.

## The Texas sharpshooter

A man fires at a barn wall and then paints a target around the tightest group of holes. When genes are grouped first and the groups are then named and interpreted, there is a risk of painting the target afterwards. The Kapha-cilia link is a good example. Obesity is a Kapha-labelled feature, and obesity is already a known hallmark of classic ciliopathies such as Bardet-Biedl and Alström syndromes. Some of what looks like Ayurveda predicting ciliary biology may simply be modern genetics already present in the phenotype annotations being returned to us with a dosha label attached.

## Correlation, mechanism and reification

Finding that a Kapha-labelled cluster is rich in ciliary genes does not mean Kapha is the cilium, or that EGLN1 is Tridosha. Treating a correlation as an identity is reification: turning an abstract organising concept into a physical thing. Dosha is a functional, inferential category in Ayurveda. Molecular correlates may illuminate it; they do not replace or prove it. Each time we write "genetic basis of Vata" in a seminar slide, we cross this line.

## Level confusion

The rare-disease papers assign dosha labels to diseases as described in a database, not to patients examined in a clinic. Classical Ayurveda reads a living person, with Prakriti, Vikriti, Agni, Sara, Satva, Desha and Kala. A disease-level label is not a patient-level diagnosis. Claims that these papers could shorten a family's diagnostic wait jump from database to bedside without any clinical study in between.

## Selective use of the classical method

Charaka's method for Anukta Vyadhi asks for three readings: dosha, adhishthana and samutthana. The mapping exercises use mainly dosha-specific features. Site and causation, which carry much of the diagnostic weight in the classical method, are largely absent. So when we say "Charaka's method reads rare diseases", we are describing a partial version of his method.

## Appeal to antiquity and to prestige

"An 1,800-year-old system" and "IIT" or "PNAS" are rhetorical weights, not evidence. Age does not make an idea correct, and an institution's name does not make a particular analysis sound. A preprint, in particular, has not yet been through peer review, and the second rare-disease paper was still a preprint when I read it. The preprint itself contains a few unexplained inconsistencies (for example, the core cluster count appears as both 2,841 and 2,814) and does not state the background set or multiple-testing correction for its enrichment analyses. These are ordinary things for peer review to fix. They are also reasons not to quote every number as settled fact.

## Hindsight and the "Ayurveda knew it all" reflex

The most damaging fallacy is ours, not the researchers'. When a modern finding is retro-fitted to a classical concept and then announced as proof that the Acharyas knew it all along, we commit hindsight bias. The Acharyas did not know about cilia, EGLN1 or VWF. What they had was a sophisticated system of phenotypic classification. It is remarkable that such a system shows any structured correspondence with modern phenotype data. Saying that is honest. Saying "Ayurveda already knew genomics" is not, and it invites ridicule from the very scientists whose respect we seek.

The table below can serve as a quick checklist the next time an Ayurgenomics headline arrives on your phone.

| **Fallacy or bias** | **How it appears** | **Question to ask** |
| --- | --- | --- |
| Circular reasoning | Dosha labels are inputs, then "discovered" as outputs | Were the doshas found in the data, or put there? |
| Base-rate neglect | Vata dominance when 82% of terms were labelled Vata | What would random labelling have produced? |
| Agreement as validity | High AC1 presented as proof | Who were the raters, were they independent and blinded? |
| Texas sharpshooter | Clusters interpreted after grouping | Was the hypothesis stated before the analysis? |
| Reification | "Kapha is ciliary", "EGLN1 is Tridosha" | Is this a correlation or a demonstrated mechanism? |
| Level confusion | Database labels used to promise bedside diagnosis | Has any patient actually been assessed? |
| Selective method | Anukta reading by dosha alone | Where are adhishthana and samutthana? |
| Appeal to antiquity or prestige | "1,800 years", "IIT", "PNAS" | What does the method show, regardless of who did it? |
| Hindsight bias | "The Acharyas knew it all" | Could this finding have been predicted from the texts beforehand? |

# 7. What we in Ayurveda must now do

Prof. Mukerji's group has opened a door. They cannot walk through it on our behalf. Most of the remaining work needs Ayurveda clinicians, teachers and scholars to do things we have rarely done well: assess phenotypes reproducibly, design prospective studies, and accept results that disappoint us. Here is what I believe the work demands.

## Make our labels independent and reproducible

1. **Independent replication of dosha labelling.** Different panels of vaidyas, from different institutions and traditions, should label the same HPO terms independently, blinded to which diseases and genes they belong to. Agreement should be reported with prevalence-adjusted statistics, along with the raw tables, so that readers can see where disagreement lies.
2. **Validated Prakriti and Vikriti instruments.** We still do not have a universally accepted, psychometrically validated, openly published Prakriti assessment tool that colleges actually use. Without reproducible phenotyping on the Ayurveda side, every genomic study inherits our measurement error.
3. **Bring back the full Anukta method.** Mapping should include adhishthana (site, srotas, dhatu) and samutthana (causative pattern), not dosha alone. This is where Ayurveda scholars, not geneticists, must lead.

## Test predictions, not post-hoc fits

1. **Pre-registered hypotheses.** Before analysis, state what the dosha framework predicts: for example, that a specific group of rare diseases will show a specific biological pattern. Register the prediction publicly. Then test it on data not used to build the framework.
2. **Negative controls and permutation.** Shuffle the dosha labels randomly and rerun the whole pipeline many times. If random labels produce similar clusters and enrichments, the dosha structure is adding little. This simple step answers much of the circularity concern.
3. **Comparison with existing tools.** Does dosha-based grouping add anything beyond what HPO's own hierarchy or standard phenotype similarity already captures? If not, it is a relabelling, not a discovery.

## Move from database to patient

1. **Prospective diagnostic accuracy studies.** Have trained vaidyas examine patients with suspected rare diseases, recording a structured Ayurvedic assessment, blinded to genetic results. Then compare their reading with the final genetic diagnosis, following the STARD reporting standard. Only such a study can tell us whether the framework helps a real family.
2. **Clinical utility and palliative care trials.** If Anukta-based reasoning is to guide supportive or palliative care in rare diseases, it must be tested for outcomes that matter to patients: symptom burden, quality of life, caregiver strain and safety.

## Build capacity inside Ayurveda

1. **Genomics literacy in BAMS and PG training.** Students should graduate able to read a GWAS, understand enrichment and multiple testing, and spot circular design. A short, well-designed module would do more for Ayurveda's credibility than a hundred seminars on "Ayurveda and genes".
2. **Ayurveda scholars as co-investigators, not label suppliers.** Our colleges and research councils should fund joint projects in which Ayurveda faculty help design questions and own the interpretation, rather than only providing classical references.
3. **Open data and code.** Label sets, mappings and analysis scripts should be public so that others can replicate, challenge and extend the work. Trust in science is built by inviting scrutiny, not by avoiding it.

## Change how we talk

Finally, we need discipline in our own speech. When we share such work, let us say: "An interesting correspondence has been found between classical sign descriptions and modern phenotype data; it remains a hypothesis that needs independent and clinical testing." That sentence is less thrilling than "Charaka decoded rare diseases". It is also true, and it will still be true when the reviewers and replication studies arrive.

# 8. Closing thoughts

Prof. Mitali Mukerji and her colleagues have spent nearly two decades doing something most of us only talk about: taking Ayurvedic concepts seriously enough to test them with modern tools. The rare-disease papers continue that tradition and build a useful bridge between classical phenotypes and the global language of rare disease. They do not, and do not claim to, prove that the doshas are written in our genes, or that Ayurveda can now diagnose rare diseases.

The danger is not in their work. It lies in how quickly we turn a careful hypothesis into a triumphant certainty, and then stop. If we rest on her team's papers and keep repeating that Ayurveda knew it all, we will have contributed nothing except applause. If instead we learn the vocabulary, apply the same rigour to our own labels, design studies that could prove us wrong, and take the work into clinics, then this bridge may one day carry real evidence across it.

Charaka told the physician not to be ashamed of not knowing a disease's name. Perhaps we should also not be ashamed of saying "we do not know yet" about what genomics will confirm. That honesty, and the hard work that must follow it, is the real continuity with the Acharyas.

# Selected references

1. Prasher B, Negi S, Aggarwal S, et al. Whole genome expression and biochemical correlates of extreme constitutional types defined in Ayurveda. J Transl Med. 2008;6:48.
2. Aggarwal S, Negi S, Jha P, et al. EGLN1 involvement in high-altitude adaptation revealed through genetic analysis of extreme constitution types defined in Ayurveda. Proc Natl Acad Sci USA. 2010;107(44):18961-18966.
3. Ghodke Y, Joshi K, Patwardhan B. Traditional medicine to modern pharmacogenomics: Ayurveda Prakriti type and CYP2C19 gene polymorphism associated with the metabolic variability. Evid Based Complement Alternat Med. 2011;2011:249528.
4. Aggarwal S, Gheware A, Agrawal A, et al. Combined genetic effects of EGLN1 and VWF modulate thrombotic outcome in hypoxia revealed by Ayurgenomics approach. J Transl Med. 2015.
5. Govindaraj P, Nizamuddin S, Sharath A, et al. Genome-wide analysis correlates Ayurveda Prakriti. Sci Rep. 2015;5:15786.
6. Prasher B, Gibson G, Mukerji M. Genomic insights into ayurvedic and western approaches to personalized medicine. J Genet. 2016;95(1):209-228.
7. Chauhan NS, Pandey R, Mondal AK, et al. Western Indian rural gut microbial diversity in extreme Prakriti endo-phenotypes reveals signature microbes. Front Microbiol. 2018;9:118.
8. Stratification of rheumatoid arthritis cohort using Ayurveda based deep phenotyping approach identifies novel genes in a GWAS. J Ayurveda Integr Med. 2022;13(3):100578.
9. Mukerji M. Ayurgenomics-based frameworks in precision and integrative medicine: translational opportunities. Cambridge Prisms: Precision Medicine. 2023;1:e15.
10. Jangir D, Joshi A, Thrigulla SR, Kumar A, Mukerji M. A systems perspective on rare diseases: integrating human phenotype ontology with the Anukta framework of Ayurveda. Research Square preprint, 2025. doi:10.21203/rs.3.rs-6639616/v1.
11. Joshi A, Sharma A, Jangir D, et al. Ayurveda based phenotype annotation integrated with Expectation Maximization algorithm reveal six biological clusters of rare diseases: potential in resolving ciliopathies. bioRxiv preprint. doi:10.1101/2024.09.13.612844.
12. Köhler S, Gargano M, Matentzoglu N, et al. The Human Phenotype Ontology in 2021. Nucleic Acids Res. 2021;49(D1):D1207-D1217.
13. Caraka Samhita, Sutra Sthana 18.44-47 (Anukta Vyadhi) and 20.11-17 (Nanatmaja Vikaras), with Ayurveda Dipika commentary of Cakrapanidatta.

---

*Share your thoughts in the comments below.*
