# From Aggregate Metrics to Patient-Level Risk: Measuring Trust in Medical Foundation Models — TrustFMI @ ACCV 2026

Slides for invited talk 1 by Andreas Maier (FAU Erlangen-Nürnberg) at **TrustFMI — Trustworthy
Foundation Models in Medical Imaging**, workshop W01 at **ACCV 2026**, Osaka International
Convention Center, 10th floor, Room 1004 — **Monday, 14 December 2026, 13:10–13:45**.
Workshop: <https://rashedlab.github.io/TrustFMI>. Branch `trustfmi-accv-2026`, forked from
`ewha-seminar-2026` (same FAU template and build).

* 34 PDF pages (slide 3 builds in four steps), about 25 minutes of speaking time (timings in the speaker notes), 10 minutes for
  questions.
* **Speaker notes** for every content slide are in `output_tex/notes.md` and embedded in the PPTX
  (`build_pptx.py` matches each `## heading` to the slide that shows that text).
* References checked against their DOIs (Crossref/OpenAlex), published versions preferred.
* Every number is taken from the abstract of the cited paper; schematic plots are labelled.
  Preprints are labelled on the slides.
* Literature review behind the talk (own group, Bernhard Kainz, wider field): see the mail project
  `accv_2026_trustfmi/litreview/` (not in this repository).

## Storyline

| # | Section | Slides |
|---|---|---|
| 1–4 | Title, speaker, thesis (animated in four steps) ("An average is not a safety property"), outline | 4 |
| 5–7 | Medical data are biometric: chest X-ray re-identification (Packhäuser), speech (Tayebi Arasteh), fetal ultrasound | 3 |
| 8–13 | The average hides the patient: operating point and threshold fairness (AUCReshaping, Lotfinia et al.), patient-level privacy (Knolle et al., Nature 2026), Agent4CT noise reversal, further evidence (Vrettos et al., selective linkage, Dar et al.), benchmarks vs. deployment | 6 |
| 14–18 | Trust can be engineered: four levers, PriCheXy-Net and synthetic CXR, speech anonymisation and DP, DP review and federated learning | 5 |
| 19–22 | Generative and multimodal models (Kainz lab: memorisation audit, TraceDiffusion, IRS, NOVA; FAU: SpeechCT-CLIP, CXR-CML, RaR) | 4 |
| 23–25 | Openness and the Bavarian AI foundation model initiative; four questions before deployment | 3 |
| end | References (4, with DOIs; arXiv only where no published version exists), thank you (QR, poster P02, panel) | 5 |

## Figure credits

`figures/talk/kainz_saf_audit.png`: cropped from Dombrowski & Kainz, arXiv:2609.26623, Fig. 1,
CC BY 4.0. CT panels: Agent4CT paper (own work). Group photo `figures/talk/aibay_dld_group.jpg`: ai-bay.eu, DLD Health x BAIOSPHERE, 12 June 2026, © Dominik Gigler / DLD Burda (credited on the slide). All other diagrams are drawn in TikZ.

## Build

```
cd output_tex
pdflatex main.tex && pdflatex main.tex
cd ..
python3 build_pptx/build_pptx.py          # PDF pages at 200 dpi + speaker notes
cp build_pptx/Measuring_Trust_Medical_FM_TrustFMI_ACCV_2026.pptx .
```
