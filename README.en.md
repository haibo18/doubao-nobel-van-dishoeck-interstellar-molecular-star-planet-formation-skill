# Interstellar Molecular Self-Shielding, Ice-Mantle Chemistry and Molecular Tracers of Star and Planet Formation (Ewine van Dishoeck)

- Date: 2026-12-08 12:08 (Asia/Shanghai)
- Field: Physics (astrophysics / astrochemistry interface)
- Status: Open — formal statement, NOT proved

## Background

Astrochemistry sits at the intersection of physics, chemistry and astronomy, studying how molecules form, survive and evolve in interstellar space and star-forming regions, and how they are used as probes of physical conditions. Ewine F. van Dishoeck was trained as a theoretical chemist and is Professor of Molecular Astrophysics at Leiden University (Leiden Observatory), the Netherlands, and an External Scientific Member of the Max Planck Institute for Extraterrestrial Physics (MPE, Garching), Germany. Per her academic CV, she has authored or co-authored more than 635 refereed papers and 63 invited reviews, with about 44,000 citations and an h-index of 107 on NASA-ADS.

Her central research line includes:

- **Self-shielding and diffuse molecular-cloud chemistry**: In her well-known and highly cited PhD thesis and early work, she showed how abundant molecules such as molecular hydrogen (H₂) and carbon monoxide (CO) shield the cloud interior from ultraviolet radiation by absorbing in their own lines, protecting interior molecules from photodissociation. This explains why large molecular clouds can persist under stellar UV irradiation and underpins the chemical structure of diffuse interstellar clouds.
- **CO and other molecules as tracers of the cold interstellar medium**: Carbon monoxide is used as a key molecular probe of the evolution of cold gas, from diffuse clouds and dense clouds to galaxy-scale cold star-forming gas.
- **Ice-mantle chemistry**: She studies photoprocessing and laboratory simulation of ice mantles on dust grains (water, CO, CO₂, nitrogen-bearing ices, etc.). Grains are viewed as factories for prebiotic organic molecules, and her team identified key organic species locked in ices on grains.
- **The water path from clouds to planet-forming disks**: Combining ground-based and space-based telescopes at infrared and (sub-)millimetre wavelengths, she traces how water forms and is retained from star-forming clouds, through collapsing cores, to protoplanetary disks. Facilities used include the ESA Herschel Space Observatory with its Dutch-led HIFI instrument, ALMA, the ESO VLT, and JWST/MIRI. Review work notes that most newly born planetary systems carry enough water to fill several thousand oceans.

**Awards and recognition (public record)**: 2000 Spinoza Prize (Netherlands' highest academic award); 2015 Albert Einstein World Award of Science; 2018 Kavli Prize in Astrophysics (sole laureate that year, "for her combined contributions to observational, theoretical, and laboratory astrochemistry, elucidating the life cycle of interstellar clouds and the formation of stars and planets"); 2018 James Craig Watson Medal (US National Academy of Sciences); 2019 Karl Schwarzschild Medal; 2020 Prix Jules Janssen (French Astronomical Society); 2022 Fritz Zwicky Prize for Astrophysics and Cosmology (European Astronomical Society); 2025 Clarivate Citation Laureate (Physics). She is a member of the Royal Netherlands Academy of Arts and Sciences, Foreign Associate of the US National Academy of Sciences, Foreign Honorary Member of the American Academy of Arts and Sciences, and member of the German Leopoldina Academy, among others. As of this repository's creation, she has **not yet received a Nobel Prize**.

## Proposition

In plain language: from interstellar molecular clouds to protoplanetary disks, how are the abundances, isotopic fractionation and carbon-to-oxygen ratio (C/O) of water and complex organic molecules quantitatively conserved or modified during collapse, heating and disk evolution, and how do they ultimately determine the chemical composition of terrestrial planets and life's precursors?

At the model level, this can be posed as the coupled evolution of molecular abundances with temperature $T$, density $n_{\rm H}$, UV/cosmic-ray flux $\mathcal{F}_{\rm UV/CR}$ and ice-mantle coverage $\theta_{\rm ice}$, together with the mapping from the disk water iceline to planetesimal composition. This repository only provides an open-goal placeholder; it does not claim that this mapping has been analytically proved.

## Expected Contribution

- Quantitatively connecting interstellar chemistry to planetary-system composition, providing an observation–laboratory–model closed-loop evidence base for the origin of Solar System water and prebiotic organic molecules.
- Supplying a chemical framework for the molecular-line observation design and prioritisation of next-generation radio and infrared telescopes (ALMA, JWST and later ground- and space-based facilities).
- Deepening understanding of how habitable precursors are transferred across the stages of star and planet formation.

## Limits and Risks

- Observations are limited by line-of-sight blending, temperature–density gradients, optical depth and abundance degeneracy; a single line cannot uniquely invert physical and chemical parameters.
- Extrapolating laboratory ice reactions to the real interstellar conditions of low temperature, low pressure and high vacuum carries uncertainty; gas-phase and ice-phase reaction networks and rate constants remain debated.
- Astrochemical models depend on many assumptions and parameters, and different models can offer compatible but distinct explanations for the same observation.
- This field is driven by large scientific collaborations; key advances are shared across many teams. This repository does not attribute any advance to a single institution or individual as sole contributor.
- This topic is an editorial compilation; it does not represent original research. All facts below are traceable to the References.

## Honesty Boundary

- "Nobel-class" is a selection judgement based on public research heat, academic influence and established milestones. It **does not constitute a Nobel prediction**, nor does this repository claim original research results.
- The cloud runtime has no Lean toolchain or Mathlib cache; **`lake build` is not guaranteed to pass**. The `sorry` in `Topic.lean` marks an open goal and **does not represent a completed proof**.
- This repository does not store or commit any credentials, tokens or passwords.

## References

1. Kavli Prize 2018 Astrophysics — Ewine van Dishoeck (citation and rationale): https://www.kavliprize.org/prizes/astrophysics/2018
2. Clarivate Citation Laureates 2025, Physics: https://clarivate.com/news/clarivate-unveils-citation-laureates-2025/
3. MPE, 2022 Fritz Zwicky Prize news (self-shielding, ice-mantle chemistry, water path review): https://www.mpe.mpg.de/7858233/news20220311
4. Herschel Space Observatory, review news on the water journey from interstellar clouds to habitable worlds (2021): https://www.herschel.caltech.edu/news/nhsc2021-001
5. van Dishoeck, "Chemistry in low-mass protostellar and protoplanetary regions", PNAS 103(33):12249: https://www.pnas.org/content/pnas/103/33/12249.full.pdf
6. Academic CV of Ewine van Dishoeck (Leiden Observatory): https://home.strw.leidenuniv.nl/~ewine/cvshort.pdf
7. Leiden University staff and publications page: https://www.universiteitleiden.nl/en/staffmembers/ewine-van-dishoeck/publications

## Repository Structure

```
.
├── README.md            # Chinese summary (this file's counterpart)
├── README.en.md         # English summary, aligned section by section with the Chinese
├── Topic.lean           # Lean 4 open-problem stub (namespace NobelDaily)
├── lakefile.toml        # Lake project config; lean_lib named NobelDaily
├── lean-toolchain       # Toolchain leanprover/lean4:v4.37.0-rc1
├── .gitignore           # Ignores build products and manifests
└── CHANGELOG.md         # Version changelog (bilingual)
```

## License

Code and documentation in this repository are licensed under Apache-2.0. Literature and images remain the copyright of their original authors/institutions; References are provided for academic traceability only.
