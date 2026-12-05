# Experimental observation of the quantum anomalous Hall effect (QAHE): zero-field quantized Hall conductance in magnetic topological insulators

- Date: 2026-12-06 03:11 (Asia/Shanghai)
- Field: Physics
- Status: Open - formal statement, NOT proved

## Background

The quantized Hall effect has long been a central macroscopic quantum phenomenon in condensed-matter physics. The ordinary integer and fractional quantum Hall effects rely on a strong external magnetic field to form Landau levels, require high-mobility samples, and are costly and constrained to implement. The quantum anomalous Hall effect (QAHE) refers to a situation in which, with no external magnetic field and no Landau levels, the anomalous Hall resistance reaches a quantized plateau h/e^2 while the longitudinal resistance drops markedly.

Theoretically, in 1988 Haldane proposed a model (the Haldane model) realizing topological edge states on a honeycomb lattice without Landau levels. Subsequent theory proposed that introducing long-range ferromagnetic order into magnetically doped three-dimensional topological-insulator thin films breaks time-reversal symmetry and opens a gap at the Dirac point of the topological surface states, allowing the QAHE to emerge.

On 14 March 2013, a joint team from the Department of Physics at Tsinghua University, the Institute of Physics of the Chinese Academy of Sciences, and Stanford University published experimental results online in Science. In molecular-beam-epitaxy (MBE) grown chromium-doped (Bi,Sb)2Te3 magnetic topological-insulator thin films (composition denoted Cr0.15(Bi0.1Sb0.9)1.85Te3), the gate-tuned anomalous Hall resistance reached the predicted quantized value h/e^2 at zero field, accompanied by a substantial drop in longitudinal resistance; under a strong magnetic field the longitudinal resistance approached zero while the Hall resistance remained at the quantized value. The co-first authors were Cui-Zu Chang, Jinsong Zhang, Xiao Feng and Jie Shen; corresponding authors included Qi-Kun Xue, Ke He, Yayu Wang, Li Lu and Xu-Cun Ma, with theoretical collaborators including Shou-Cheng Zhang, Xi Dai and Zhong Fang.

This direction is regarded as a high-impact condensed-matter candidate. In 2026 Clarivate named Qikun Xue a Citation Laureate in Physics for experimental observation of the quantum anomalous Hall effect. Xue also received the 2020 Fritz London Memorial Prize, the 2024 American Physical Society Oliver E. Buckley Condensed Matter Physics Prize (shared with Ashvin Vishwanath, the first Chinese recipient of that prize), the 2018 China State Natural Science Award (First Prize), and the 2016 Future Science Prize in Physical Science; in June 2024 he received the 2023 State Preeminent Science and Technology Award of China.

## Open proposition

In plain terms: in a two-dimensional magnetic topological-insulator thin film, when the chemical potential lies inside the ferromagnetically opened surface-state gap and the system sustains both long-range ferromagnetic order and an insulating bulk, the Hall resistance at zero external field should reach the quantized plateau h/e^2 (corresponding to Hall conductance e^2/h), the longitudinal conductance should approach zero, and the chiral-edge-transport QAHE state should form.

The formal target is recorded as an open conjecture stub in Topic.lean: candidateStatement is currently the placeholder proposition True, and the candidate theorem closes with sorry, marking an open goal rather than a proved result.

## Expected contribution

- Theoretical: the QAHE is an experimental realization of topological band theory in a real magnetic material, providing a controllable platform for chiral edge states, topological magnetism, edge transport and many-body correlations.
- Application: if a field-free quantized edge channel could be realized at higher temperature, and eventually at room temperature, it could point toward a new generation of low-power, low-dissipation transistors and electronics, avoiding the strong external magnetic field required by the ordinary quantum Hall effect.
- Extension: magnetic topological insulators and the QAHE are candidate parent material systems for exploring more novel quantum states such as topological superconductivity and chiral Majorana edge states.

## Limitations and risks

- Demanding temperature: reported quantization was measured at extremely low temperatures (millikelvin range), far from room-temperature application.
- High material requirements: the system must sustain long-range ferromagnetic order together with bulk insulation; disorder, phase separation and doping uniformity introduced by magnetic doping strongly affect the degree of quantization.
- Reproducibility and material extension: the conditions for reproducing quantization across different magnetic dopants (Cr, V, etc.) and different topological-insulator hosts remain under study; the quantized temperature and plateau flatness are constrained by sample quality.
- Boundary distinction: the theoretical basis of topological phase transitions and topological bands is covered by the 2016 Nobel Prize in Physics (Thouless, Haldane, Kosterlitz); the integer quantum Hall effect (1985) and fractional quantum Hall effect (1998) have also been awarded. This topic focuses on the 2013 experimental observation of the QAHE and does not duplicate those theoretical foundations or already-awarded directions. Theoretical collaborator Shou-Cheng Zhang passed away in 2018.
- This repository does not claim that the QAHE has been engineered into a device, nor does it constitute a prediction of any future prize.

## References

- Chang, C.-Z. et al. Experimental Observation of the Quantum Anomalous Hall Effect in a Magnetic Topological Insulator. Science 340(6129), 167-170 (2013). DOI: 10.1126/science.1234414. https://www.science.org/doi/10.1126/science.1234414
- Department of Physics, Tsinghua University: Xue Qikun and colleagues publish in Science the first experimental discovery of the quantum anomalous Hall effect. https://www.phys.tsinghua.edu.cn/info/1059/4151.htm
- American Physical Society, 2024 Oliver E. Buckley Condensed Matter Physics Prize Recipient: Qikun Xue. https://www.aps.org/programs/honors/prizes/prizerecipient.cfm?last_nm=Xue&first_nm=Qikun&year=2024
- SUSTech News Hub: President Qikun XUE receives Oliver E. Buckley Condensed Matter Physics Prize (2023). https://newshub.sustech.edu.cn/en/html/202310/40830.html
- Clarivate: Citation Laureates 2026 in Physics. https://clarivate.com/citation-laureates/physics/
- Xinhua: China honors outstanding scientists, sci-tech innovations (2024-06-24). https://english.news.cn/20240624/073ac232003e4a06aecb27e94174b271/c.html

## Repository structure

- README.md: Chinese abstract (this repository primary Chinese file).
- README.en.md: English abstract aligned section by section with the Chinese version.
- Topic.lean: Lean 4 open conjecture stub, namespace NobelDaily.
- lakefile.toml: Lake project configuration; defaultTargets and lean_lib are named NobelDaily.
- lean-toolchain: pinned toolchain leanprover/lean4:v4.37.0-rc1.
- .gitignore: ignores /.lake, *.olean, *.ilean, lake-manifest.json and /.lakebuild.
- CHANGELOG.md: 0.1.0 initial entry, bilingual Chinese and English.

## Honesty boundary

- The award-candidate designation is a topic selection based on public research visibility, citation impact and existing prizes. It does not constitute a prize prediction, nor does it claim original research results produced by this repository.
- The cloud runtime has no Lean toolchain and no Mathlib cache; lake build is not guaranteed to pass. The sorry in Topic.lean does not represent a completed proof.
- No credentials or access tokens are stored or committed in this repository.

## License

Apache-2.0. Refer to the license terms in the repository; when citing material here, follow the primary sources listed in References.
