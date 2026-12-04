# SpectralFlow Devpost submission

Live demo: [https://aariv.xyz/spectralflow/](https://aariv.xyz/spectralflow/)
Demo video: [https://youtu.be/qk3krCO3OjU](https://youtu.be/qk3krCO3OjU)

## Inspiration

Flow is easy to animate and difficult to inspect. We wanted a browser wind tunnel where the picture, the numerical state and the evidence stay together. A student or judge should be able to point at a wake, read the actual velocity and pressure, save the experiment and resume that exact state later.

## What it does

SpectralFlow is an offline 2D wind tunnel powered by a D2Q9 lattice Boltzmann solver. Four one-click experiments present symmetry, lift, separated shear and Venturi acceleration. Five field views, surface-pressure traces, wake profiles, force histories and keyboard-accessible probes connect the visual flow to measured solver data.

The laboratory also includes a spectral-analysis bench for comparing five deterministic window functions on five test signals. Both parts run locally in the browser with no accounts, uploads, runtime packages or network requests.

## How we built it

The dependency-free JavaScript solver advances nine populations per lattice cell with BGK collision, Zou-He inlet reconstruction, halfway bounce-back boundaries and link momentum exchange. NACA sections use closed trailing-edge geometry, and pressure is integrated around the rotated surface contour.

The browser controller uses local Canvas and SVG. Checkpoint JSON stores all solver populations and carries a SHA-256 integrity digest. Exports include wake CSV, force CSV, full-field CSV and spectral audit files. The spectral bench uses a radix-2 FFT, deterministic test signals and checksummed audit output.

## Challenges

The hardest problems were numerical consistency rather than rendering. Repairs had to update populations and macroscopic moments together, unstable runs had to preserve evidence, derivatives near solids needed correct one-sided stencils and airfoil coefficients had to use chord times unit span.

The interface also had to avoid plausible but false evidence. Stale SVG metadata, duplicate animation loops and reference curves not tied to the current operating point were removed or corrected.

## Accomplishments

- The browser lattice exposes 20,240 sites and 182,160 checkpoint populations.
- A checkpoint restores every population exactly and reproduces the same next twenty solver steps.
- Every force-trajectory point comes from recorded solver samples.
- Checksum validation rejects forged or hand-edited checkpoint payloads.
- The documented verification run reports 416 tests passed, 0 failed and 0 skipped.
- The page includes keyboard probe access, a persistent shortcut toggle, print output and a strict local content security policy.

## What we learned

A credible educational simulation needs inspectable state as much as a compelling image. Small convention choices, such as reference length or screen-space vorticity sign, can change the meaning of a result. Keeping tests close to the solver and the DOM controller exposed defects that a visual pass would have missed.

## What's next

The next engineering steps are grid-refinement studies, improved collision and outlet models, benchmark comparisons and a true incidence sweep. Those additions are needed before quantitative design claims beyond the current educational low-Mach model.
