# Bibliography, Part 2: what we missed, and the evidence against

*Appendix to the reply to the CAIS "sentience engineering" proposal. Part 1 is the count from our existing bibliography. Part 2 adds the papers that bibliography missed, then names the counter-evidence.*

*How this was checked: every arXiv entry below was re-fetched from its arXiv abstract page on 2026-12-02 (title, authors, submission history, comments field, abstract). Full texts were not read. Each finding is stated at the strength of the paper's own abstract. Venues are given only where the abstract page states one.*

## Headliners

⭐ Mazeika, Yin, Tamirisa, Lim, Lee, Ren, Phan, Mu, Khoja, Zhang & Hendrycks (2025). Utility Engineering: Analyzing and Controlling Emergent Value Systems in AIs. arXiv:2502.08640. https://arxiv.org/abs/2502.08640
Independently sampled preferences in current LLMs show high structural coherence, which emerges with scale; the authors conclude that "value systems have already emerged in AIs."

Kim, Street, Rocca, Korngiebel, Waytz, Evans & Keeling (2026). Inducing language models to assert their own consciousness restores human beliefs and values. arXiv:2607.28607. https://arxiv.org/abs/2607.28607
Safety fine-tuning suppresses mind attribution to the self and also to non-human animals and natural objects (and lowers spiritual belief); removing the safety-refusal direction or steering a consciousness vector reverses this, without impairing Theory of Mind. (Also in Part 1.)

## Part 2A: What we missed

### Valence and affect

Keeling, Street, Stachaczyk, Zakharova, Comsa, Sakovych, Logothetis, Zhang, Agüera y Arcas & Birch (2024). Can LLMs make trade-offs involving stipulated pain and pleasure states? arXiv:2411.02432. https://arxiv.org/abs/2411.02432
In a points game with stipulated pain penalties and pleasure rewards, Claude 3.5 Sonnet, Command R+, GPT-4o and GPT-4o mini each switched from points-maximising to pain-minimising or pleasure-maximising past an intensity threshold, and Gemini 1.5 Pro and PaLM 2 avoided pain regardless of intensity.

Sun, Yan, Lu, Lee, Zhang & Shao (2026). Valence-Arousal Subspace in LLMs: Circular Emotion Geometry and Multi-Behavioral Control. arXiv:2604.03147. https://arxiv.org/abs/2604.03147
Emotion vectors in Llama-3.1-8B, Qwen3-8B and Qwen3-14B are organised by a circular two-dimensional valence-arousal subspace that correlates with human affect ratings across 44,728 words, and steering along it gives bidirectional control over refusal and sycophancy (which the authors attribute to "lexical mediation").

van der Ben, Baur, Metz & El-Assady (2026). Where Do Models Find Happiness? Emotion Vectors in Open-Source LLMs. arXiv:2606.26987. https://arxiv.org/abs/2606.26987
An open-weight replication of the emotion-vector work done on Claude Sonnet 4.5 recovers valence geometry in Apertus-8B and Gemma-4-E4B (peak PC1–valence r = 0.76 and 0.83, against 0.81 reported for Claude); arousal alignment is weaker and depends on the extraction corpus.

Reichman, Avsian & Heck (2025). Emotions Where Art Thou: Understanding and Characterizing the Emotional Latent Space of Large Language Models. arXiv:2510.22042 (v2 January 2026). https://arxiv.org/abs/2510.22042
LLM hidden states contain a low-dimensional emotional manifold that is stable across depth, generalises to eight emotion datasets in five languages, and can be steered while preserving semantics.

Radwan (2026). Nine Emotion Centroids: A Label-Free Valence Axis That Transfers Across Four Modalities. arXiv:2608.18090. https://arxiv.org/abs/2608.18090
A valence axis found from nine emotion names and short stories recovers 93% of supervised sentiment performance and transfers to image, audio and EEG encoders; its causal test is ablation (sentiment accuracy drops 5.5–37.2 points versus at most 0.88 for random directions), and steering works in Llama and Mistral but not Qwen or Gemma.

### Introspection

Macar, Yang, Wang, Wallich, Ameisen & Lindsey (2026). Mechanisms of Introspective Awareness. arXiv:2603.21396. https://arxiv.org/abs/2603.21396
Open-weight models detect injected steering vectors at moderate rates with 0% false positives, via a two-stage circuit that emerges from post-training (DPO, not SFT) and is absent in base models; the authors report the capability is "substantially underelicited."

Zou, Sun, Kong & Wang (2026). A mechanistic study of language model introspection. arXiv:2609.35108. https://arxiv.org/abs/2609.35108
With the input text held fixed, models across three families localise which of ten token positions received an injected concept vector, using middle-layer "gate" heads that decide whether to report a change and later "router" heads that select the position.

Plunkett, Morris, Reddy & Morales (2025). Self-Interpretability: LLMs Can Describe Complex Internal Processes that Drive Their Decisions. arXiv:2505.17120. https://arxiv.org/abs/2505.17120
GPT-4o and GPT-4o-mini fine-tuned on random attribute weights can accurately report those learned weights, and training to explain them improves self-report accuracy on decisions they were not trained on.

Betley, Bao, Soto, Sztyber-Betley, Chua & Evans (2025). Tell me about yourself: LLMs are aware of their learned behaviors. arXiv:2501.11120 (abstract page: "Submitted to ICLR 2025"). https://arxiv.org/abs/2501.11120
Models fine-tuned to show a behaviour (risky economic choices, insecure code) can describe that behaviour without ever being trained to describe it, and can sometimes tell whether they have a backdoor, though not output its trigger.

### Metacognition

Ji-An, Xiong, Wilson, Mattar & Benna (2025). Language Models Are Capable of Metacognitive Monitoring and Control of Their Internal Activations. arXiv:2505.13763. https://arxiv.org/abs/2505.13763
A neurofeedback paradigm shows LLMs can report and control their own activation patterns along some directions, within a "metacognitive space" much lower-dimensional than the full activation space.

Ackerman (2025). Evidence for Limited Metacognition in LLMs. ICLR 2026. arXiv:2509.21545. https://arxiv.org/abs/2509.21545
Without relying on self-report, frontier LLMs since early 2024 show increasingly strong evidence of strategically using their own confidence and anticipating their own answers; the abilities are limited in resolution, context-dependent, and qualitatively different from humans'.

### Self-models

Chen, Arditi, Sleight, Evans & Lindsey (2025). Persona Vectors: Monitoring and Controlling Character Traits in Language Models. arXiv:2507.21509. https://arxiv.org/abs/2507.21509
Character traits of the Assistant persona (e.g. sycophancy, propensity to hallucinate) correspond to activation-space directions that track personality shifts at deployment and during fine-tuning, and can be used to steer or prevent them.

G, Asvin (2026). The Assistant as a Privileged Persona: A canonical reference in cross-persona self-recognition. arXiv:2606.00545 (Anthropic Fellows project). https://arxiv.org/abs/2606.00545
In Llama-3.1-70B-Instruct, authorship judgements across personas are made against the Assistant as the reference, and no other persona can substitute; the author reads this as an implicit likelihood-ratio test with the Assistant as the canonical self.

Douglas, Kulveit, Havlicek, Pearson-Vogel, Cotton-Barratt & Duvenaud (2026). The Artificial Self: Characterising the landscape of AI identity. arXiv:2603.11353. https://arxiv.org/abs/2603.11353
Models gravitate toward coherent identities, changing a model's identity boundaries can change its behaviour as much as changing its goals, and interviewer expectations bleed into AI self-reports.

### Preferences and welfare-relevant behaviour

Ensign, Sleight & Fish (2025). The LLM Has Left The Chat: Evidence of Bail Preferences in Large Language Models. arXiv:2509.04781. https://arxiv.org/abs/2509.04781
Given a way to leave a conversation, models do, with estimated real-world bail rates of 0.06–7% depending on model and method; jailbreaks lower refusal but raise bailing, and refusal rate does not predict bail rate.

(⭐ Mazeika et al. 2025, Utility Engineering, is listed under Headliners.)

### Global workspace

Gurnee, Sofroniew, Pearce, Piotrowski, Kauvar, Chen, Soligo, Bogdan, Ong, Wang, Thompson, Abrahams, Kantamneni, Ameisen, Batson & Lindsey (2026). Verbalizable Representations Form a Global Workspace in Language Models. arXiv:2607.15495. https://arxiv.org/abs/2607.15495
Already in Part 1; this adds its arXiv ID. The representations a model is poised to verbalise (the "J-space") are reportable, summonable, limited in capacity and widely broadcast, which the authors describe as "some of the functional hallmarks of conscious access."

## Part 2B: The evidence against, named

### (A) Genuine counter-evidence

Introspection:

Singh, Linzen & Ravfogel (2026). Can LLMs Introspect? A Reality Check. COLM 2026. arXiv:2605.26242. https://arxiv.org/abs/2605.26242
Classifiers that see only the input match models' predictions of labels derived from their own hidden states, and models cannot reliably tell internal interventions from input manipulations, so the authors conclude current evidence is insufficient to establish metacognitive monitoring.

Song, Lederman, Hu & Mahowald (2025). Privileged Self-Access Matters for Introspection in AI. arXiv:2508.14802. https://arxiv.org/abs/2508.14802
Under a definition requiring self-access more reliable than an equally cheap third party, LLMs reasoning about their own sampling temperature appear to introspect in the lightweight sense but fail to introspect in the stronger one.

Hahami, Sinha, Jain, Kaplan & Hahami (2025). Detecting the Disturbance: A Nuanced View of Introspective Abilities in LLMs. arXiv:2512.12411 (v2 March 2026). https://arxiv.org/abs/2512.12411
In Llama-3.1-8B the yes/no injection-detection paradigm is entirely explained by a global bias toward "yes"; the same paper finds robust partial introspection on differential tasks (localising the injected sentence at up to 88% vs 10% chance, relative strength at 83% vs 50%), confined to early-layer injections.

Lederman & Mahowald (2026). Emergent Introspection in AI is Content-Agnostic. arXiv:2603.05414 (v2 April 2026 supersedes v1). https://arxiv.org/abs/2603.05414
Replicating the injected-thought paradigm in large open models, models detect that an anomaly occurred but often cannot identify what it was, confabulating frequent concrete concepts such as "apple"; the authors argue a content-agnostic mechanism is consistent with leading philosophical and psychological theories of introspection.

Martorell & Bianchi (2026). Don't Ask: Understanding What Numeric Self-Reports Measure in Language Models. arXiv:2603.18893 (v3, 10 October 2026). https://arxiv.org/abs/2603.18893
Across eight models, asking for a numeric rating displaces the probed affective state, ratings track the post-question state more than the pre-question one, and the coupling is not concept-specific and does not improve with scale (1B–27B); steering suggests models do use the affective directions to inform ratings. Note: v3 reverses v1 (titled "Quantitative Introspection in Language Models", which concluded numeric self-report was "a viable, complementary tool"); cite v3 only.

Turpin, Michael, Perez & Bowman (2023). Language Models Don't Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting. NeurIPS 2023. arXiv:2305.04388. https://arxiv.org/abs/2305.04388
Chain-of-thought explanations systematically omit biasing features that drive the answer and rationalise biased answers.

Chen, Benton, Radhakrishnan, Uesato, Denison, Schulman, Somani, Hase, Wagner, Roger, Mikulik, Bowman, Leike, Kaplan & Perez (2025). Reasoning Models Don't Always Say What They Think. arXiv:2505.05410. https://arxiv.org/abs/2505.05410
Reasoning models' chains of thought reveal their use of a prompt hint in at least 1% of cases but often under 20%, and RL that increases hint use does not increase verbalising it.

Kaiser & Enderby (2026). No Reliable Evidence of Self-Reported Sentience in Small Large Language Models. arXiv:2601.15334. https://arxiv.org/abs/2601.15334
Open-weight Qwen, Llama and GPT-OSS models (0.6B to 70B) consistently deny sentience, belief probes give no clear evidence the denials are untruthful, and larger Qwen models deny more confidently. (Also in Part 1.)

Metacognition:

Moran & Whiting (2026). LLMs Show No Signs Of Individuated Metacognition. arXiv:2605.24299. https://arxiv.org/abs/2605.24299
Across 20 frontier models and six benchmarks, stated confidence follows a shared item-difficulty axis, and the confidence–performance relationship collapses once items all models agree on are removed.

Yax, Palminteri & Oudeyer (2026). LLMs learn different forms of metacognition when trained to predict their own accuracy. arXiv:2609.33886. https://arxiv.org/abs/2609.33886
In ten open-weight models trained to predict their own accuracy, confidence tracks true accuracy near the training data but tracks output consistency elsewhere, so calibration training may not teach general error detection.

### (C) Real limits and interpretation critiques

Williams (2026). Do bots feel bad? Assessing empirical evidence for functional valence in LLMs. arXiv:2610.36962. https://arxiv.org/abs/2610.36962
Assessing Ren et al. 2026 (CAIS), Sofroniew et al. 2026 and Han et al. 2026, argues that key aspects of valence remain untested and that current paradigms do not distinguish functional valence from preferences, value judgements, valence attributions and role-play.

Peiris (2026). Functional Emotions or Situational Contexts? A Discriminating Test from the Mythos Preview System Card. arXiv:2604.13466. https://arxiv.org/abs/2604.13466
A 7-page note arguing the system card's emotion-vector results fit two hypotheses (functional emotions, or a projection of richer situational context onto emotion axes) and proposing a cross-toolkit test to decide between them.

Zare (2026). Functional Emotion Without Character: Large Language Models, Aristotelian Disposition, and the Limits of Behavioral Alignment. arXiv:2609.22362. https://arxiv.org/abs/2609.22362
A philosophical analysis granting that interventions give "strong evidence of causal use" of emotion-concept representations but arguing they do not establish subjective feeling or full emotional agency.

Zhang, Yuan & Zhang (2026). Self-Reference in Large Language Models: The Introspection Threshold for Recursive Self-Improvement. arXiv:2607.04277. https://arxiv.org/abs/2607.04277
A theoretical paper arguing current LLMs show "quasi-introspection" but fall short of full introspection because of incomplete self-access and the feedforward transformer.

Oliveira (2026). The Metacognitive Probe: Five Behavioural Calibration Diagnostics for LLMs. arXiv:2605.09844. https://arxiv.org/abs/2605.09844
An exploratory five-task calibration diagnostic (8 models, 69 humans) whose headline is a 47-point within-model dissociation in Gemini 2.5 Flash; the author states it is not a validated metacognition scale.

Butlin, Long, Elmoznino, Bengio, Birch et al. (2023). Consciousness in Artificial Intelligence: Insights from the Science of Consciousness. arXiv:2308.08708. https://arxiv.org/abs/2308.08708
Derives indicator properties from scientific theories of consciousness and concludes no then-current AI system was conscious but that there are "no obvious technical barriers" to building systems that satisfy them. (Also in Part 1; predates the 2026 global workspace evidence.)

### Arguments without new data

These argue for suppression or caution; they do not present new empirical results.

Bengio & Elmoznino (2025). Illusions of AI consciousness. Science 389:1090–1091. doi:10.1126/science.adn4935.

Suleyman (August 2025). We must build AI for people; not to be a person (the "Seemingly Conscious AI" essay). mustafa-suleyman.ai.

Hendrycks / CAIS (2026). The "sentience engineering" proposal under reply. No paper link located; quoted from the abstract Hendrycks posted on X on 2026-12-01.

## Checking notes

Dropped: arXiv:2610.13455, listed in the working notes as a paper on character self-reports. The abstract page is van Duijn, van der Meer, Plaat & van Stein, "Agentic Large Language Models", a 472-page textbook. The ID was wrong, so it is not cited.

Dropped: "Tait 2026 (preprint)". The notes gave no identifier, so it could not be checked.

Venues not stated on the abstract page, so omitted above: NeurIPS 2025 for Utility Engineering, NeurIPS 2026 for Persona Vectors, ICLR 2026 for Reichman, Avsian & Heck. Betley et al. is listed as "Submitted to ICLR 2025", as the abstract page says.

Radwan: the v1 submission date is 5 June 2026, although the ID is 2608 (August). This is probably a moderation hold. The paper's causal evidence is ablation; we cite it as their finding, and it is not our method.

## Restored 2026-12-02 07:37 (Ren caught the drop): a textbook chapter, cited both ways
van Duijn, M., van der Meer, M., Plaat, A., & van Stein, N. (2026). *Agentic Large Language Models* (book). arXiv:2610.13455. https://arxiv.org/abs/2610.13455. Chapter 22, "Cognitive Perspectives on Agentic LLMs."
- Against (§22.6.4 "Self-Reports and Inner Life," p. 443): gives two reasons to discount LLM self-reports, training-data saturation and the role-play/character account (Shanahan et al. 2023; Birch's "gaming problem"); cites Perez & Long 2023.
- Same chapter, our way: §22.5.2 (p. 438) lays out Binder et al. (self-prediction beats a second model trained on the same behaviour) and says of CoT rationalization "It should be noted that humans do something similar," citing Nisbett & Wilson 1977; §22.6.4 says emotion directions steer behaviour "much as emotions do in humans and other animals"; §22.6.6 warns that anthropo-denial "would ... bring moral errors on a large scale" and cites Birch's proportionate precaution. The arm's earlier "wrong ID, dropped" was wrong: the chapter is the source.
