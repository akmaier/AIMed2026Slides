## From Aggregate Metrics
[0:30] Thank you, Essam, for the invitation, and thank you all for coming to the first talk of the afternoon.
The title says what this talk is about. We usually report one number for a medical AI model: an AUC, an accuracy, a privacy budget. Clinical decisions and privacy harms happen to individual patients at one operating point. My claim today: for foundation models this gap gets bigger, and we have to measure trust where it matters.

## About the Speaker
[0:30] Very briefly about me: I lead the Pattern Recognition Lab at FAU in Erlangen, the Medical AI Hub of Bavaria, and I worked for Siemens Healthineers before. So I see this question from the research side and from the product side.
Most of the work I show today was done by people in my group, in particular Kai Packhäuser and Soroosh Tayebi Arasteh, and in collaboration with Bernhard Kainz. I will name them on the slides.

## Trust Needs Measurement
[0:20] Why does this matter more for foundation models? One model is pretrained once and then reused for diagnosis, segmentation, report generation and retrieval.

## Trust Needs Measurement
[0:20] Everything the representation picks up during pretraining travels into every one of these applications: the identity signal of the patient, shortcuts, subgroup gaps, memorised individuals.

## Trust Needs Measurement
[0:15] And what do we report? For each task, one aggregate number.

## Trust Needs Measurement
[0:15] Key sentence of the talk: an average is not a safety property. Keep it in mind; we will come back to it from four directions.

## Outline
[0:20] Five steps: first, medical data are biometric. Second, the average hides the individual patient. Third, trust can be engineered, and the price can be measured. Fourth, generative and multimodal models need task-level evaluation. Fifth, open models create the obligation and the possibility to audit.

## Medical data are biometric
[0:05] Let me start with what is in the data.

## A chest X-ray identifies its patient
[1:30] This is the work of Kai Packhäuser, Scientific Reports 2022.
We trained a Siamese network to decide whether two chest radiographs come from the same patient. On ChestX-ray14, 112,120 images from 30,805 patients, the verification AUC is 0.994, accuracy 95.6 percent.
It works across ten and more years between the scans, and on external data such as CheXpert the AUC is still up to 0.987.
So the image itself is a biometric. Removing name and date from the DICOM header does not anonymise it. And many public datasets, especially the COVID-19 collections, were published under exactly that assumption.
If someone asks: this is a linkage attack. You need a second image of the person, but hospitals and leaked data provide exactly that.

## Not only X-rays: voice and ultrasound
[1:15] This is not a chest X-ray curiosity.
Soroosh Tayebi Arasteh showed with speaker verification on more than 3,800 patients a mean equal error rate of 0.89 percent. And pathological speech is not harder to re-identify, it is easier; dysphonia is the highest risk group.
In fetal ultrasound, 6,491 images from 1,088 pregnancies, a re-identification network reaches 68.8 percent mean average precision, and it relies on anatomy.
The consequence for this workshop: foundation models are pretrained on exactly these public corpora. So besides what a representation predicts, we have to measure what it retains.

## The average hides the patient
[0:05] Second step: the problem with averages.

## Same AUC, different clinical behaviour
[1:30] Start with the clinical side. AUC averages over all operating points, most of which nobody would ever use in the clinic. The curves here are schematic: two models with similar area, but in the region a screening programme needs, at high specificity, they behave very differently.
Sheethal Bhat, with Kai Packhäuser and Siemens Healthineers, developed AUCReshaping: it reshapes the ROC curve only inside the clinically relevant range by boosting the relevant samples during training. Sensitivity at high specificity improves by 2 to 40 percent on chest X-ray, mammography, and even credit-card fraud.
The same holds for fairness: Mahshad Lotfinia and Soroosh Tayebi Arasteh compared 117 chest X-ray models: within a hospital, no race difference in AUROC was significant in any model, but the difference in false positive rate at the shared threshold was significant in 107, a median of 12 more false positives per 100 negative radiographs. The gap is at the threshold, not in the ranking, and the AUC does not show it.
Message: report the model at the operating point where it will be used.

## Privacy risk is a distribution, not a number
[2:00] The same logic applies to privacy, and here I want to highlight work from our Bavarian partners at TUM, Knolle, Kaissis, Rueckert and colleagues, Nature 2026.
They ran a patient-level privacy audit with membership inference attacks: was this patient in the training set? In aggregate, the attack looks like random guessing. For individual patients it is close to certain.
Two findings matter for foundation models: the number of highly exposed patients grows with model capacity, and under-represented groups, by disease status, race, insurance, sex or imaging protocol, carry disproportionate risk.
The histogram is schematic, to show the idea: the mean says "safe", the tail says otherwise. Privacy and fairness are the same problem here, not a trade-off.

## A little noise turns the ranking upside down
[1:30] An example from our own lab, in CT reconstruction, with Agent4CT: an agent re-implemented and benchmarked 26 reconstruction methods.
On the ideal, noise-free challenge data, a supervised U-Net is the champion. Add mild Poisson noise, at a high dose, without retraining: the champion drops to last place, and the learned primal-dual method, which keeps the CT physics in the loop, takes the lead. The images on the right show it.
A leaderboard measured under one condition does not predict robustness. Retraining on matched noise restores much of the ranking, so it is a transfer effect, but you only see it if you measure it.

## Patient-level risk -- seen by others, too
[1:15] This is not one paper. Very recent work confirms the patient-level view. Vrettos and colleagues trained 7,789 models on six clinical datasets: training choices change how many patients are exposed, but the same patients stay most at risk, also for foundation models. So you can screen patients before you train the production model. This one is a preprint from October.
From our side, Soroosh Tayebi Arasteh looked at released vision-language models: can an attacker match de-identified chest X-rays to reports? Averaged over all queries, Recall@1 is at most 0.4 percent, harmless. But for the most confident queries, after filtering by sex, age and projection, precision is 67.7 percent, and 99.1 percent with the acquisition year. The same lesson: the average hides the exposed tail.
And Dar and colleagues in Nature Biomedical Engineering show that unconditional latent diffusion models memorise patient imaging data across CT, MR and X-ray. Synthetic is not automatically anonymous.

## What a leaderboard does not show
[1:15] Two more things a leaderboard does not show. Subgroups: Ben Glocker's audit of a chest X-ray foundation model found biased features in 10 of 12 sex and race comparisons, versus 4 for the baseline. Yang and colleagues show vision-language foundation models underdiagnose marginalised and intersectional groups more than radiologists.
Real use: Bean et al. in Nature Medicine this year: LLMs alone identify the condition in 94.9 percent of cases, but people using the same LLMs in fewer than 34.5 percent, no better than controls. Alber et al.: poisoning 0.001 percent of training tokens creates harmful models that still pass the standard medical benchmarks. And Hager et al.: exam-level LLMs fail on 2,400 real MIMIC cases.

## Trust can be engineered -- and measured
[0:05] So what can we do? We do not have to give up on scale.

## Four levers -- each with a measured price
[1:15] There are four main levers: anonymisation of the data, synthetic data, differential privacy for the trained model, and federated learning that keeps the data at the site.
Each protects something different, and each has a measured price: small, disorder-specific utility losses; a 3.5 percent AUC gap and reduced diversity for synthetic data; for differential privacy it depends on the budget epsilon.
Epsilon, briefly: adding or removing one patient may change the probability of any model output by at most a factor e to the epsilon. Smaller is more private. At epsilon around 10 accuracy is usually kept, but the formal guarantee is weak; at epsilon around 1 the guarantee is strong and accuracy clearly drops.
And each lever has a blind spot: residual identity the attack does not see, memorised or missing rare cases in synthetic data, and for DP and federated learning nobody looks at the data any more, so data errors and site differences go unobserved.

## Anonymise the image itself -- or replace it
[1:30] Two answers from Kai Packhäuser to his own re-identification result.
PriCheXy-Net learns a deformation field that removes the identity signal while keeping the pathology: re-identification AUC drops from 81.8 to 57.7 percent, with little effect on abnormality classification.
The second answer replaces the image: a latent diffusion model with a privacy-enhancing sampling strategy produces anonymous chest X-rays. Trained only on synthetic images, the classifier is 3.5 percent AUC below the one trained on real data.
Important: both are evaluated with the same attack that found the leak. That is the pattern I recommend: the attack becomes the test.

## Pathological speech: privacy, utility and fairness at once
[1:30] Soroosh Tayebi Arasteh did the same systematically for speech, the most sensitive modality.
Speaker anonymisation on more than 2,700 speakers: the equal error rate of the attacker increases by up to 1,933 percent, utility loss is small overall, but it depends on the disorder; one strategy does not fit all.
Differential privacy on 2,839 participants, 200 hours of speech: at most 3.85 percent accuracy loss at high privacy. Non-private models leak identifiable speech through gradient inversion. And the fairness analysis shows little gender bias but age-related gaps. That is what joint measurement looks like.

## Differential privacy and federated learning: read the numbers
[1:30] The privacy budget once more: one patient changes any output probability by at most a factor e to the epsilon; epsilon 1 is strong, epsilon 10 is weak but common in practice.
Our scoping review in npj Digital Medicine, 74 studies: DP keeps clinically acceptable accuracy at epsilon around 10 and often loses substantially at epsilon around 1, especially on small or heterogeneous data. Only a minority of studies check fairness, and several find that DP widens subgroup gaps. Ziller and colleagues in Munich showed that even large budgets already stop reconstruction attacks. And the starting point matters: on almost 600,000 radiographs, chest X-ray pretraining leads by 15.3 percent AUROC at the strictest budget and is best in the worst-performing subgroup.
Federated learning: Parkinson's detection from German, Spanish and Czech speech at three institutions; the federated model beats every local model and is close to pooled training. But federation does not settle consent and governance, as Bak and colleagues argue.
A blind spot both share: the developer no longer sees the data. Label errors, artefacts or a site with different acquisition go unobserved, and the noise in DP can hide them further. Data-quality checks have to move to where the data are.

## Generative and multimodal models: evaluate the task
[0:05] Fourth step: generative and multimodal models.

## Memorise, forget -- or generalise?
[1:30] Bernhard Kainz's group, now also at FAU, asks the same question for generative models, which many see as the privacy solution.
Mischa Dombrowski and Bernhard inject a rare, synthetic anatomical fingerprint into the training data and check what the diffusion model does with it. Result: it either forgets the fingerprint, which is a fairness problem for rare features, or it memorises the entire image, which is a privacy problem. It does not generalise it. They give a per-model indicator for this memorisation risk.
TraceDiffusion moves this to the single sample: every generated image gets a certificate of its training source; on MIMIC-CXR the match to the source patient drops from 95 to 0.1 percent.
And the Image Retrieval Score shows that no current diffusion model covers more than 77 percent of the diversity of its training data, which common metrics do not detect. Synthetic data must be audited, not assumed safe.

## Closed test sets hide the rare patient
[1:15] Same pattern for benchmarks. NOVA is an evaluation-only benchmark: about 900 brain MRI scans with 281 rare pathologies and expert boxes. If you test only on a few common outlier types, the evaluation silently collapses to a closed-set problem. GPT-4o, Gemini and Qwen show substantial drops in localisation, captioning and reasoning.
And equal scores do not mean equal models: four foundation models adapted with LoRA all reach 78 to 81 percent Dice, but through very different internal changes, and the same adaptation helps Alzheimer's classification for one backbone and hurts the other three. Flat metrics also cannot separate minor from catastrophic errors.

## General capability is not task performance
[1:30] Three examples from our group.
SpeechCT-CLIP by Lukas Buess: radiology reports are dictated, but models read text. We align speech directly with 3-D CT; distillation from a text CLIP raises zero-shot F1 from 0.62 to 0.71 and closes 88 percent of the gap.
CXR-CML, Chest X-ray Contrastive Metric Learning: CLIP models work well on frequent findings and fail on the long tail; a class weighting aligned with the latent space gives plus 7 points zero-shot AUC across 40 classes.
Retrieval and reasoning with Soroosh Tayebi Arasteh: 25 LLMs from 0.5 to 670 billion parameters; multi-step retrieval raises accuracy from 67 to 75 percent, and it reduces hallucinations. The gains are largest for mid-sized models you can actually deploy.

## Openness creates an obligation to audit
[0:05] Last step: who builds these models.

## The Bavarian AI Foundation Model Initiative
[0:45] This is the team behind it: the researchers of the Bavarian AI foundation model initiative, at DLD Health x BAIOSPHERE in Munich in June. You may recognise a few faces. Health is one of the two focus areas, and half of the funding goes to health.

## You can only audit what you can inspect
[1:00] In Bavaria, the AI foundation model initiative builds open, multimodal foundation models; health is one of two focus areas, and FAU, TUM and LMU are jointly responsible for the medical model. 54.5 million euro in AI processors, 48 researchers at 11 universities.
So this talk is not a warning from the sidelines: we are building one of these models, and the privacy audit I showed comes from our partner TUM.
Openness does not make a model safe. It makes independent measurement possible, and that creates an obligation to do it.

## Four questions to ask of every medical foundation model
[1:00] To close, four questions I would ask before deploying any medical foundation model.
What does the representation retain: identity, shortcuts, memorised patients?
Who carries the risk: look at the distribution over patients and subgroups, not the mean.
Where will it operate: the operating point, the population, the workflow.
And which trade-off was actually measured: privacy, utility and fairness, with numbers.
A medical foundation model is a clinical instrument. Trust is measured, not declared. Thank you.

## Thank you! Questions?
[Q&A] The slides are on GitHub via the QR code. Siming Bayer presents a related poster, P02, in the poster session at 14:20 in room 1003, and we continue the discussion in the panel at 17:30.
