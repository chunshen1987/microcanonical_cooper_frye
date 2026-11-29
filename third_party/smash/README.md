# Vendored SMASH code and particle table

These files come from the [SMASH revision current at the sampler's July 2023 compatibility update](https://github.com/smash-transport/smash/tree/34e8dfec7fbe791983dceb8ea6093c0152b912dc),
`34e8dfec7fbe791983dceb8ea6093c0152b912dc`.

The sampler uses SMASH for PDG codes, vectors, kinematics, angles, random
number generation, numerical helpers, and string parsing. The particle table
comes from SMASH's `input/particles.txt`.

In this copy, modified on 2026-11-29, the random number source retains the
engine and seed generation. The `BesselSampler` class and its logging
dependency were omitted. The PDG, random, and string utility headers include
their standard-library dependencies explicitly for current compilers.

The vendored C++ files are licensed under GPL-3.0-or-later. See [LICENSE](LICENSE)
and [AUTHORS.md](AUTHORS.md) for upstream terms and attribution. The original
sampler source retains its [BSD-3-Clause license](../../LICENSE). Distribution of
the combined sampler library and executable is subject to GPL-3.0-or-later.
The two UTF8-CPP helpers in `stringfunctions.h` are covered by the
[Boost Software License](UTF8-CPP-LICENSE).
