# Documented Accountability, Undocumented Repair

## Incident evidence, identification limits, and four scenarios for AI harm governance to 2030

**Final research proposal** — Project 11, Group 11 ("Team Iron Men")

**Authors:** Siddhant Mathapati and Weican Ye

**Target journal:** *Futures* (Elsevier). **Anchor article:** Alon, Haidar, Haidar and Guimón (2025), *Futures* 165, 103514.

**Evidence base:** AI Incident Database export of 19 October 2026 (SHA-256 pinned; 1,749 incidents, 7,955 reports).

**Date:** 23 November 2026. **Length:** approximately 4,000 words in the main text, excluding references and appendix.

<!--PAGEBREAK-->

## Summary

AI governance instruments — liability regimes, the AI Act's conformity machinery, platform rules — presume two things about the world: that a responsible party can be identified, and that an injured party has a route to repair. Foresight on AI governance, by contrast, is built largely from expert expectation, and expectation is rarely tested against what has actually been recorded. This proposal sets an incident-grounded counterweight.

Using a pinned snapshot of the AI Incident Database (1,749 incidents, 7,955 reports, 1983–2026), we draw a stratified probability sample of 164 recent cases (130 from 2024–25, 34 from 2026), double-code each for actor structure, accountability clarity, documented response and documented redress, adjudicate disagreements, and estimate design-weighted rates. Three results organise the paper. First, response is not remedy: institutional action is documented in about 55 per cent of weighted 2024–25 cases, a remedy route in only 14 per cent. Second, the accountability gradient runs through attribution rather than multiplicity. Verified single- and multi-actor cases do not differ in documented redress (−2.0 percentage points), and the contrast is not identified by this archive (worst-case bounds −79.5 to +77.5); meanwhile the 68 per cent of weighted cases whose actors cannot be verified carry both the weakest clarity and the least documented repair. Third, classification lag bounds foresight: 62.5 per cent of 2026 cases remain unclassified, so near-term signposts cannot yet be read from the most recent year.

We convert these results into four conditional 2030 scenarios defined by accountability clarity and remedy access, each with observable signposts, case-linked claims and explicit revision rules. The contribution is a protocol for turning an incident archive into falsifiable governance evidence — and a discipline for stating what such evidence cannot establish.

## 1. Positioning

The futures literature on artificial intelligence is rich in expectation and thin in friction. Alon, Haidar, Haidar and Guimón (2025) synthesise thirteen Delphi studies published between 2014 and 2024 and report what expert panels expect: sectoral trajectories in health care, manufacturing and journalism; timelines for capability; and cross-cutting challenges of equitable access, governance and workforce adjustment. The paper is careful and methodologically self-aware, but its authority is epistemic throughout. It reports what experts believe, and no element of its design could later be shown to have been wrong.

Incident archives invert that epistemic structure. The AI Incident Database (McGregor, 2021) records harms that have already occurred, each linked to the press reports that describe it, and now covers more than 1,700 cases across four decades. An archive is not, however, evidence until it is coded. Existing work on incident data uses such records to catalogue failure modes and to build risk taxonomies (Slattery et al., 2026), or to argue normatively for auditing and accountability infrastructures (Raji et al., 2020; Wieringa, 2020). What is missing is a measurement: a reliable, design-weighted estimate of how often the record actually shows a responsible party, an institutional response, and a route to repair — and an honest account of what that measurement cannot identify.

That question has become urgent for a specific reason. The instruments now being built attach duties to identifiable actors. Product liability asks who placed the system on the market; the AI Act asks which provider's conformity assessment failed (European Parliament and Council, 2024); platform governance asks which host failed to act. Each presumes a duty-bearer that the record can name and a claimant who can reach it. If responsibility is usually visible in the record while repair usually is not, then the governance debate is aimed at the wrong bottleneck, and the foresight literature is measuring the wrong variable.

This paper therefore does two things at once. Substantively, it measures accountability, response and redress on a probability sample of recent incidents. Methodologically, it treats identification as a first-class result: for the paper's central contrast, we report a worst-case bound rather than a confidence interval, because the archive cannot support more. That move is what allows the paper to speak to *Futures*: scenario sets are only useful if their signposts can fail, and signposts can only fail if the evidence base that generates them is explicit about its limits (Börjeson et al., 2006).

The thesis is correspondingly narrow. In the incident record, accountability is more often clear than not; a remedy route is rarely documented; and the constraint that binds is attribution, not the number of organisations involved. The evidence supports the first two claims directly, and the third only as a bound — which is the point.

## 2. Background and the gap

### 2.1 Foresight without a test

Delphi studies aggregate expert judgement through structured, iterative questionnaires. Their strengths — anonymity, iteration, controlled feedback — are also the source of their central weakness: the output is a consensus about expectations, not a measurement of the world. The methodological literature is candid about this, and Alon et al. (2025) themselves note the importance of expert selection and the diversity of perspectives. What the design cannot supply is a falsification condition. A scenario that no observation could contradict is a description of the authors' priors.

Scenario methodology offers a partial remedy. Börjeson et al. (2006) distinguish predictive, explorative and normative scenario types, and the distinction matters here: a normative scenario ("accountable repair by 2030") is a target, not a forecast, and should be paired with observable conditions under which it would be revised. The scenario literature is well supplied with typologies and comparatively poorly supplied with cases in which a published signpost was later scored against the record. That asymmetry is the opening this paper takes.

### 2.2 The accountability turn and its blind spot

A second literature has spent a decade building accountability infrastructures: internal algorithmic audits (Raji et al., 2020), accountability mappings, documentation regimes, and ethics-based auditing (Mökander & Floridi, 2021). This work is largely about organisational process — what firms should document, disclose and review — and it has been effective at shifting practice. It has been less concerned with a narrower question: conditional on harm having occurred and been recorded, does the record show that the harmed party had a route to repair?

The distinction is not pedantic. A complaints channel is a route; a successful complaint is a remedy. An apology is a response; compensation is a remedy. Regulatory practice routinely conflates the two, and so does the incident record, which is written by journalists and curators rather than by claimants. Making the distinction operational — documented, explicitly absent, unclear — is a precondition for measuring anything at all.

Data protection law already supplies the template for the narrower object. The GDPR gives data subjects a right to an effective judicial remedy and a right to compensation (Articles 79 and 82), and both are rights to a route rather than guarantees of an outcome (European Parliament and Council, 2016). Redress capacity, in other words, is a legal structure that a record can be expected to show or to omit.

### 2.3 The gap

Three things are missing from the literature taken together, as far as we can establish. We are not aware of a design-weighted estimate of accountability, response and redress on a probability sample of recent AI incidents; of a reliability statistic attached to such coding that is honest about how the labels were produced; or of a scenario set whose signposts are derived from, and revisable against, the same incident evidence. This proposal supplies all three, and reports the identification limits that come with them.

## 3. Research questions

The study is organised around four questions, ordered from description to identification to foresight.

*Table 1. Research questions, instruments and inferential status.*
<!--W:1.3,4.9,4.9,2.4,3.1-->
| RQ | Question | Evidence and instrument | Exhibit | Inferential status |
|---|---|---|---|---|
| RQ1 | Which actor and risk configurations accompany unclear accountability? | Archive screen of risk domain by actor-string group; adjudicated clarity codes on the sample | 1A, 1B, 1C, 1D | Descriptive, design-weighted |
| RQ2 | How does documented response and redress differ by verified actor structure? | Adjudicated response and redress codes, weighted by design | 2A, 2B, 2C, 2D | Descriptive contrast with interval only where identified |
| RQ3 | How sensitive are the findings to missing classification, unclear coding and reporting depth? | Per-domain missing-data bounds; four unclear-handling policies; report-depth thresholds | 3A, 3B, 3C, 3D | Identification bounds, not confidence intervals |
| RQ4 | What conditional 2030 scenarios, measurable signposts and later-case revisions follow? | Two-axis scenario protocol; 7 claims, 8 signposts, 12 later-case judgements | 4A, 4B, 4C, 4D | Structured judgement, explicitly not a forecast |

Two design commitments follow from the table. First, RQ1 and RQ2 are descriptive questions and are reported as such: the paper estimates shares of a defined archive, and does not claim population incidence or causal effect. Second, RQ3 is not a robustness appendix but a substantive result. Where the archive cannot identify a quantity, the paper says so and reports the bound, because the bound is itself informative about what incident evidence can support.

## 4. Data

The evidence base is a single pinned export of the AI Incident Database dated 19 October 2026, carrying 1,749 incidents, 7,955 linked reports and 7,507 populated entity records. The file's SHA-256 hash is fixed in the analysis code, and the pipeline refuses to run against any other file; every output is written with its own hash to a manifest. This is a small piece of engineering with a large evidentiary payoff: the paper's numbers can be reproduced from the artefact, not from a description of it.

A source audit precedes any analysis. Incident and report identifiers are unique and complete; there are no exact duplicate incident rows. Coverage is uneven in ways that constrain the paper: the risk domain is missing for 253 incidents (14.5 per cent), the deployment sector for 1,543 (88.2 per cent), 812 report URLs are blank, and 63 non-blank URLs repeat across records. These are reported as audit findings, not repaired silently, because each one bounds a claim the paper can make.

Two cohorts are defined. The *construction* cohort covers 2024–2025 (770 incidents), the period in which current governance instruments were being negotiated and applied. The *later* cohort covers 2026 (267 incidents) and serves as the challenge set for the scenarios. Cases before 2024 are outside the coded population: report counts, taxonomy coverage and the composition of the archive change substantially across the decade, and the paper's claim concerns the present governance moment rather than the full history. The 2026 cohort is treated as partial throughout; 62.5 per cent of its incidents remain unclassified, which is itself one of the paper's findings.

The data are public records of harm, many involving named individuals. The study introduces no new human subjects, but it does handle material about identifiable people; the paper quotes incident identifiers and published summaries rather than personal details, and does not reproduce names of affected individuals.

## 5. Design and methods

### 5.1 Sampling

Cases are sampled independently within strata defined by year and by a screening variable: whether the recorded developer and deployer strings are identical, different, or unknown. The screening variable is deliberately crude. It is not a measure of organisational structure — that is what coding is for — but it is available for the whole population and correlates with the structure we expect to matter, so it improves the precision of the design at no cost to the analysis.

*Table 2. Sampling design by cohort.*
<!--W:3.0,2.2,2.4,4.6,2.2,2.2-->
| Cohort | Years | Population | Strata | Target per stratum | Sampled |
|---|---|---|---|---|---|
| Construction | 2024–2025 | 770 | 2 years × 3 screening groups | 30 | 130 |
| Later | 2026 | 267 | 1 year × 3 screening groups | 20 | 34 |
| Total | 2024–2026 | 1,037 | 9 | — | 164 |

Strata smaller than the target are taken in full. Each selected case retains its inclusion probability and design weight (the inverse of the sampling fraction), and all estimates are weighted. The design is not self-weighting, and the strata are not pooled as if they were: because the screening groups differ by more than an order of magnitude in size, an unweighted tabulation would describe the sample rather than the archive. Reporting the weights is therefore part of the method, not an appendix.

### 5.2 Instrument

Four fields are coded for every selected case, and a fifth row records the evidence behind them.

*Table 3. Coding instrument and decision rules.*
<!--W:3.4,5.0,8.2-->
| Field | Categories | Decision rule |
|---|---|---|
| Actor group | one organisation; multiple organisations; unknown | Legal or organisational identity and role must be verified; a name alone is insufficient |
| Accountability clarity | clear; unclear | Clear requires a documented, identifiable responsible party *and* its role; otherwise unclear |
| Response | documented; explicitly absent; unclear | An institutional action after the incident; allegations and descriptions of harm do not qualify |
| Redress | documented; explicitly absent; unclear | An accessible remedy, appeal or compensation route; a route is not a successful remedy |
| Evidence | URL and note | A public source per row, with field-specific quotation or paraphrase |

Two rules carry most of the coding burden and most of the paper's credibility. "Explicitly absent" requires affirmative evidence of absence; the absence of evidence is coded "unclear". And "documented" requires an institutional action or an accessible route, not the description of a harm or the allegation of one. These rules are stated in a published codebook, applied to every row, and preserved with the evidence note so that any single code can be traced to a source.

### 5.3 Procedure and validation

Every sampled case is coded twice, once in each of two independent coder slots, and then adjudicated into a single analysis record. The pipeline fails closed. Identifiers in the review files must match the sampled identifiers exactly; every value must fall inside its allowed set; every evidence URL must be a well-formed HTTP(S) address; the two slots must be filled by two distinct coders; no evidence field may be blank. Any violation stops the run. The result is that the paper cannot report a rate computed over an incomplete or inconsistent coding file — the failure mode that most incident studies cannot rule out.

This is a deliberately conservative design, and it has a cost: the pipeline reports nothing at all until the evidence files are complete. We regard that cost as the point. A descriptive claim about an archive is only as good as the completeness of the coding behind it, and a pipeline that can silently skip a case will eventually do so.

### 5.4 Reliability

*Table 4. Inter-coder agreement on the double-coded sample (n = 164).*
<!--W:5.4,4.0,3.6,3.6-->
| Field | Double-coded cases | Agreement | Cohen's kappa |
|---|---|---|---|
| Actor group | 164 | 98.2% | 0.969 |
| Accountability clarity | 164 | 100.0% | 1.000 |
| Response | 164 | 92.1% | 0.838 |
| Redress | 164 | 96.3% | 0.875 |

The kappa values are high, and one of them is a warning rather than a comfort. Perfect agreement on accountability clarity, combined with the finding in Section 6 that every verified single-actor case is coded clear, indicates that the variable is close to definitional in that stratum: where one organisation is identified, clarity follows. The paper therefore reports the joint distribution of clarity and actor group rather than a correlation between them, and does not treat clarity as an independent measure of institutional behaviour.

A second caveat is more important, and it is stated in the analysis itself. The two label sets originated in shared, AI-assisted draft passes followed by team verification and adjudication. Kappa here describes the consistency of the saved label sets, not the reliability of two independent human coders. To address the difference, the work plan includes a blind re-code: thirty cases, stratified across actor groups, coded by a reviewer who has not seen the drafts or the adjudication, with agreement and any changes reported. If the blind re-code diverges materially, the paper reports both sets and treats the divergence as a finding about codebook ambiguity rather than suppressing it.

### 5.5 Estimators

Group rates are weighted shares: the sum of design weights for cases in a category, divided by the sum of weights in the group. The headline contrast is a weighted risk difference in documented redress between verified multi-actor and single-actor cases. Uncertainty comes from a stratified bootstrap with 1,000 replicates, resampling within strata and recomputing the weighted difference, with the seed fixed so the interval is reproducible.

Three suppression rules protect the paper from over-reading its own numbers. An interval is withheld when either group has fewer than ten cases, fewer than five documented outcomes or fewer than five other outcomes, or when fewer than 95 per cent of bootstrap replicates are finite. A complete-case comparison is withheld when excluding unclear cases leaves no variation in the outcome. And where neither rule applies but the design is still weak, the paper reports the point estimate with an explicit statement that it is descriptive. These rules are declared before results are read, which is what makes the empty cells in Section 6 interpretable rather than embarrassing.

### 5.6 Scenario protocol

The scenario set is built from the two uncertainties the evidence can actually speak to: whether accountability is clear, and whether a remedy route is documented. Crossing two states yields four scenarios. Each scenario carries an assumption, a revision rule, between two and four observable signposts, claims tied to reviewed construction cases, and a challenge log of later cases judged to support, challenge or leave unclear the scenario's premise.

Signposts are defined on three measurable quantities — the weighted share of cases with clear accountability, with documented response and with documented redress — with thresholds and directions declared in advance. A threshold crossing triggers researcher review; it does not confirm a scenario. This is the discipline the foresight literature lacks, and it is why the signposts can be scored against the 2026 cohort at all.

## 6. Preliminary results

The analysis pipeline has been executed end to end on the pinned snapshot. All sixteen exhibits are generated, and the status ledger records them as such; nothing in this section is projected or illustrative.

### 6.1 What the record shows

*Table 5. Weighted accountability, documented response and documented redress by verified actor group, 2024-25.*
<!--W:4.2,3.4,3.0,3.0,3.0-->
| Verified actor group | Weighted share of 2024–25 cases | Accountability clear | Response documented | Redress documented |
|---|---|---|---|---|
| One organisation | 22.3% | 100.0% | 59.1% | 22.5% |
| Multiple organisations | 9.3% | 51.6% | 37.4% | 20.5% |
| Unknown | 68.4% | 44.6% | 54.7% | 10.4% |
| All reviewed cases | 100% | 57.6% | 54.1% | 14.0% |

Three patterns stand out. First, response and remedy separate sharply: institutional action is documented roughly four times as often as a remedy route (54.1 against 14.0 per cent), and the gap is widest exactly where attribution is weakest (44 percentage points in the unknown group). Second, single- and multi-actor cases differ in documented response (59.1 against 37.4 per cent) but not in documented redress (22.5 against 20.5 per cent). Third, the largest group in the weighted population is the one the record cannot resolve: 68.4 per cent of 2024–25 cases have no verified actor structure, and that group has both the lowest clarity and the least documented repair.

{{FIG:project11_notebook_figures/figure_2D_response_redress.png|Figure 1. Documented response and documented redress by verified actor group, weighted (2024–25 cohort, n = 130). Response is documented more often than a remedy route in every group, and the gap is widest where actor structure is unknown. Source: Project 11 analysis, exhibit 2D.}}

The finding on explicit absence deserves separate statement, because it governs how the whole variable should be read. Across 130 reviewed construction cases, no case was coded "explicitly absent" for either response or redress. Every case is either documented or unclear. That is not a coding failure; it is a property of the archive. Journalists and curators record remedies when they exist and are silent when they do not, so the record's silence cannot be read as institutional failure. The paper's outcome is therefore *documented* remedy, and the phrase "no remedy" is one the data cannot support.

### 6.2 What the record cannot identify

The central contrast of RQ2 is a null, and the paper's contribution depends on reporting it correctly.

*Table 6. Sensitivity of the headline contrast to the treatment of unclear cases.*
<!--W:6.2,5.4,5.0-->
| Policy for unclear codes | Weighted difference (multiple minus one organisation) | Interval |
|---|---|---|
| Unclear counted as not documented | −0.020 | suppressed |
| Exclude unclear cases (complete case) | undefined | undefined |
| Unclear counted as documented | 0.000 | suppressed |
| Worst-case identification bound | — | −0.795 to +0.775 |

The point estimate is minus two percentage points, and it moves to zero when unclear cases are counted as documented. The complete-case analysis is undefined, because with no case coded "explicitly absent", dropping unclear cases leaves only documented outcomes and no variation to compare. And the worst-case bound spans 157 percentage points. The honest conclusion is not that multiplicity does not matter, but that this archive cannot tell us whether it does — and that any paper claiming otherwise from incident data is over-reading its source.

Report depth does not rescue the comparison. Restricting to cases with at least three linked reports moves the estimate to −3.4 percentage points (n = 41); at five reports it reaches −18.3 points (n = 18), and no interval survives the suppression rules in either case. The direction is suggestive and the sample is not.

Missing classification bounds the analysis from the other side. Sixty-eight of 770 construction incidents (8.8 per cent) carry no risk domain, and per-domain extreme bounds are wide: malicious misuse spans 50.9 to 59.7 per cent of construction incidents, while socioeconomic and environmental harms span 0.8 to 9.6 per cent. These are identification ranges, not confidence intervals, and their upper limits are not jointly attainable. Their purpose is to show how much of the domain composition is an artefact of missing classification rather than a finding about harm.

{{FIG:proposal_figures/figure_3B_risk_bounds.png|Figure 2. Per-domain extreme bounds on the share of 2024–25 incidents, with 68 of 770 cases unclassified. Bars are identification ranges, not confidence intervals; the upper limits are not jointly attainable. Source: Project 11 analysis, exhibit 3B.}}

### 6.3 Scenario placement

The four scenarios cross accountability clarity with documented remedy access.

*Table 7. Scenario structure: two axes, four combinations.*
<!--W:3.6,6.5,6.5-->
| Clarity / remedy access | Remedy documented (high) | Remedy undocumented (low) |
|---|---|---|
| Clarity high | S1 Accountable repair | S2 Visible responsibility, limited remedy |
| Clarity low | S3 Remedy before full attribution | S4 Diffuse responsibility, limited remedy |

Observed values place the record closest to S4 and S3 rather than S1 and S2. Weighted accountability clarity is 57.6 per cent in 2024–25 and 52.2 per cent in 2026, both below the 70 per cent signpost threshold; documented redress is 14.0 and 15.7 per cent, both below the 25 per cent threshold. Under the protocol declared in advance, the "high clarity" premise of S1 and S2 is therefore already triggered for review, and the high-remedy premise of S1 and S3 is not supported by the current record. That is what a signpost is for: it converts a scenario from an assertion into a position that later evidence can move.

{{FIG:project11_notebook_figures/figure_4B_observed_signposts.png|Figure 3. Observed signpost values for the construction (2024–25) and later (2026) cohorts against declared thresholds. The 2026 cohort is partial and subject to reporting lag. Source: Project 11 analysis, exhibit 4B.}}

The later-case challenge log adds a caution that the aggregate rates conceal. Of twelve 2026 cases judged against the scenarios, six support the scenario they are attached to, five challenge it and one is unclear. Several challenges document actual reinstatement, compensation or regulatory action — cases in which repair occurred even though actor structure was unclear. The scenarios should therefore be read as statements about the *documented* distribution of repair, not about its occurrence.

## 7. Contribution and paper outline

The paper makes three contributions.

**Empirical.** To our knowledge, it provides the first design-weighted, double-coded, adjudicated measurement of accountability clarity, response and redress on a probability sample of recent AI incidents, with a codebook that separates documented, explicitly absent and unclear, and with the weights, the reliability statistics and the raw coding available alongside the results.

**Methodological.** It demonstrates how to report what an incident archive cannot identify. The suppression rules, the worst-case bounds and the undefined complete-case estimate are presented as results rather than hidden as limitations, and they change the substantive conclusion: the multiplicity contrast is not identified, while the attribution gradient is.

**Foresight.** It converts the measurement into four conditional scenarios with observable signposts and explicit revision rules, and shows that the current record already triggers revision of the optimistic scenarios. The protocol is transferable to any harm archive with time-stamped cases.

The manuscript is planned at approximately 9,000 words, with five exhibits in the main text and eleven in an appendix.

*Table 8. Planned manuscript structure.*
<!--W:1.6,11.0,4.0-->
| Section | Content | Words |
|---|---|---|
| 1 | Introduction: the governance presumption and the evidentiary gap | 1,000 |
| 2 | Foresight, accountability and the documentary record | 1,400 |
| 3 | Data, sampling and instrument | 1,600 |
| 4 | What the record shows: clarity, response, redress | 1,400 |
| 5 | What the record cannot identify: bounds and nulls | 1,100 |
| 6 | Four scenarios, signposts and later-case revisions | 1,300 |
| 7 | Discussion: attribution as the binding constraint | 900 |
| 8 | Conclusion | 300 |

## 8. Validity, limitations and ethics

*Selection.* The archive is media-derived, largely English-language and curated by volunteers; it records what was reported, not what occurred. Report counts measure curation effort rather than reach. The paper therefore describes the archive and never population incidence.

*Documentary outcomes.* "Documented" is a property of the record, not of the world. The absence of any "explicitly absent" code is the clearest illustration: the archive is silent where institutions are silent, and silence is coded unclear. Every rate in the paper should be read with the word "documented" attached.

*Coding.* The label sets were produced in AI-assisted draft passes with team verification and adjudication. The blind re-code in the work plan is the mitigation, and its result will be reported whether or not it is flattering. Perfect agreement on clarity is treated as a design warning, not a validation.

*Design.* The sample is small, the weights are wide, and subgroup comparisons at the tail — five or more reports, for instance — rest on fewer than twenty cases. No interval is reported where the suppression rules forbid one.

*Time.* The 2026 cohort is partial and subject to annotation lag; 62.5 per cent of its cases are unclassified. No trend claim is made from 2026, and the later cohort is used as a challenge set, not as a forecast.

*Scenarios.* The four scenarios are authorial judgements informed by the evidence, not outputs of a model. Their thresholds are illustrative monitoring triggers, declared as such, and the paper does not claim predictive validity for them.

*Ethics and AI use.* The study uses public records and introduces no new human subjects. It handles material about identifiable people, so the manuscript quotes incident identifiers and published summaries rather than personal details. AI assistance in coding drafts, scenario drafting and language editing is disclosed in the manuscript and in the analysis provenance file, with the division of labour between human judgement and machine suggestion stated explicitly.

*Availability.* The pinned workbook hash, the analysis notebook, the coding files, the exhibit inventory and the results archive are prepared for deposit, subject to the archive's terms of use.

## 9. Work plan

The analysis is complete; the remaining work is validation, writing and submission.

*Table 9. Ten-week work plan.*
<!--W:1.8,9.8,5.0-->
| Weeks | Work | Output |
|---|---|---|
| 1–2 | Blind re-code of 30 cases; codebook revision; adjudication of divergences | Updated reliability table; codebook v2 |
| 3 | Replace exhibit 1B (the affected-party field is populated in 99–100 per cent of cases and discriminates nothing); freeze the analysis file | Final exhibit set; frozen results |
| 4–5 | Draft sections 1–3 | Introduction, literature, design |
| 6–7 | Draft sections 4–6 with exhibits | Results and scenarios |
| 8 | Draft sections 7–8; internal review by both authors | Full draft |
| 9 | Language edit; reference check; exhibit captions | Submission draft |
| 10 | Cover letter, data statement, deposit package | Submission |

## References

Alon, I., Haidar, H., Haidar, A., & Guimón, J. (2025). The future of artificial intelligence: Insights from recent Delphi studies. *Futures*, 165, 103514. https://doi.org/10.1016/j.futures.2024.103514

Börjeson, L., Höjer, M., Dreborg, K.-H., Ekvall, T., & Finnveden, G. (2006). Scenario types and techniques: Towards a user's guide. *Futures*, 38(7), 723–739. https://doi.org/10.1016/j.futures.2005.12.002

European Parliament and Council of the European Union (2016). Regulation (EU) 2016/679 on the protection of natural persons with regard to the processing of personal data (General Data Protection Regulation). *Official Journal of the European Union*, L 119, 1–88.

European Parliament and Council of the European Union (2024). Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). *Official Journal of the European Union*, L 2024/1689, 12 July 2024.

McGregor, S. (2021). Preventing repeated real world AI failures by cataloging incidents: The AI Incident Database. *Proceedings of the AAAI Conference on Artificial Intelligence*, 35(17), 15458–15463. https://doi.org/10.1609/aaai.v35i17.17817

Mökander, J., & Floridi, L. (2021). Ethics-based auditing to develop trustworthy AI. *Minds and Machines*, 31(2), 323–327.

Raji, I. D., Smart, A., White, R. N., Mitchell, M., Gebru, T., Hutchinson, B., Smith-Loud, J., Theron, D., & Barnes, P. (2020). Closing the AI accountability gap: Defining an end-to-end framework for internal algorithmic auditing. In *Proceedings of the 2020 Conference on Fairness, Accountability, and Transparency* (pp. 33–44). ACM. https://doi.org/10.1145/3351095.3372873

Slattery, P., Saeri, A. K., Grundy, E. A. C., Graham, J., Noetel, M., Uuk, R., Dao, J., Pour, S., Casper, S., & Thompson, N. (2026). The AI risk repository: A meta-review, database, and taxonomy of risks from artificial intelligence. *Patterns*, 101517. https://doi.org/10.1016/j.patter.2026.101517

Wieringa, M. (2020). What to account for when accounting for algorithms: A systematic literature review on algorithmic accountability. In *Proceedings of the 2020 Conference on Fairness, Accountability, and Transparency* (pp. 1–18). ACM.

## Appendix A. Exhibit inventory

*Table A1. Exhibit inventory: sixteen exhibits and what each carries.*
<!--W:1.6,1.8,10.2,3.0-->
| Exhibit | Form | Carries | Status |
|---|---|---|---|
| 1A | Table | Risk domain by actor-string group, 2024–25 | Generated |
| 1B | Figure | Affected-party field coverage, 2024–25 | Generated; to be replaced |
| 1C | Table | Weighted accountability clarity by verified actor group | Generated |
| 1D | Figure | Evidence matrix for the first 15 reviewed construction cases | Generated |
| 2A | Table | Weighted response distribution by verified actor group | Generated |
| 2B | Figure | Documented redress by report depth | Generated |
| 2C | Table | Weighted multi-minus-single difference in documented redress | Generated; interval suppressed |
| 2D | Figure | Response and redress as distinct outcomes | Generated |
| 3A | Table | Unclassified share by year, 2024–2026 | Generated |
| 3B | Figure | Per-domain extreme bounds under missing classification | Generated |
| 3C | Table | Four unclear-handling policies and the worst-case bound | Generated |
| 3D | Figure | Report-depth thresholds 1, 3 and 5 | Generated |
| 4A | Table | Scenario evidence ledger and claims | Generated |
| 4B | Figure | Observed signpost values against declared thresholds | Generated |
| 4C | Table | Later-case challenge log, 12 judgements | Generated |
| 4D | Figure | Scenario traceability: claims, cases, signposts, challenges | Generated |
