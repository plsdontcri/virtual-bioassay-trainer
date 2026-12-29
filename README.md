# virtual-bioassay-trainer
https://plsdontcri.github.io/virtual-bioassay-trainer/

A free, self-contained practice tool for postgraduate pharmacology students. It simulates an isolated organ bath connected to a digital physiograph so students can record contractions, perform calculations, and receive line-by-line marking.

What it includes

Interactive apparatus setup: A diagram of the isolated organ bath and digital physiograph with 13 parts. Hover over, click, or focus any part to read its name and purpose.

Guided beginner demo: A four-chapter walkthrough covering the parts of the setup, types of bioassay, isolated tissues used, and a complete simulated four-point run on specimen 5000.

Three assay types:

Four-point bioassay (parallel-line assay with analysis of variance, parallelism testing, and 95% confidence limits using Fieller's theorem).

Three-point bioassay (two standard doses and one unknown dose).

Quantal bioassay (all-or-none response across five groups of 10 animals, with empirical probit calculation and median effective dose estimation).

Three tissue preparations:

Acetylcholine on frog rectus abdominis (90 seconds contact time).

Histamine on guinea pig ileum (30 seconds contact time).

Acetylcholine on chicken ileum (30 seconds contact time).

Practice and examination modes: Practice mode starts with five standard doses recorded on the digital physiograph screen. Examination mode starts with a clean screen and a 20-minute timer that submits automatically when time ends.

Reproducible specimens: Entering the same specimen number, preparation, and assay reproduces the exact same unknown strength, allowing a teacher to assign one number to an entire class.

How to use it

Open the page: Visit the live link hosted on GitHub Pages, or download index.html and open it in any web browser. No installation or build step is needed.

New to bioassay? Click Start guided demo to walk through the equipment, assay types, tissues, and a worked example.

Explore the setup: Hover over, click, or focus any part in the diagram at the top to see its name and function.

Run a graded assay (four-point or three-point):

Choose your assay type, preparation, mode, and optional specimen number.

Select Standard or Unknown, pick a volume in millilitres, and click Give dose to record contractions on the digital physiograph screen and the dose-response plot.

Select suitable doses from the steep middle part of the curve (for four-point, keep the dose ratios equal), then click Record the Latin square.

Enter your mean responses, log dose ratio, log potency ratio, and unknown strength. Click Check my working for step-by-step feedback out of 20 marks, or Show worked solution.

Run a quantal assay:

Choose Quantal (all-or-none) from the Assay menu.

Click Administer all five groups (or give each group one at a time).

Enter the empirical probit for each responding group between 10% and 90%.

Estimate the logarithm of the median effective dose and the median effective dose at probit 5.0, then check your answer.

Notes and limitations

This tool is designed for self-practice and teaching, not graded formal examinations. A student can enter the same specimen number in practice mode to view the solution.

Tissue sensitivity, curve steepness, and solution strengths are invented for teaching and are not laboratory reference values.

Progress is stored only in your browser on the device you use, and only examination scores are saved.

The trainer supports practice and does not replace your department's protocol.

## Credits and acknowledgments

This trainer was designed, directed, and reviewed by [Your Name].

- **Claude (Anthropic):** Initial build of the single-file trainer, simulation model, marking scheme, and handover notes.
- **Gemini (Google):** Redesign into the virtual organ bath and digital physiograph setup, interactive parts diagram, chicken ileum preparation, quantal bioassay mode, and guided beginner demonstration.

All pharmacological formulas, dose orders, and teaching text should be verified against standard textbooks and departmental protocols before use in formal assessment.
