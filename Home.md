# gratinglab

gratinglab is a Python package for measuring the groove profiles of
diffraction gratings from AFM scans and for computing the diffraction efficiency
of a grating from such a profile. The AFM metrology is the part in regular use;
the efficiency solvers are experimental.

These pages are published from [`docs/`](https://github.com/jamccoy/gratinglab/blob/master/docs) and from the metrology
window's help pages in the repository, which is the source of truth. Edit them
there; edits made here are overwritten by the next publish.

## Start here

| If you want to | Read |
|---|---|
| Know where the project is and what is next | **[roadmap](roadmap)** |
| Write a solver, or file a bug about a sign | **[conventions](conventions)** (normative) |
| See what has actually been established, with evidence | **[findings](findings)** |
| Find the literature behind a method | **[references](references)** |
| Run or read a mutation-testing sweep | **[mutation-testing](mutation-testing)** |
| Analyse an AFM scan: the metrology window's own guide | **[AFM overview](AFM-overview)**, then the AFM pages in the sidebar |
| Correct for the tip, or pick a ScanAsyst-Air preset | **[AFM tip correction](AFM-tip-correction)** |
| See how much the groove shape varies down a scan | **[AFM swath statistics](AFM-swath-statistics)** |

## The shape of it

```
AFM scan  ->  BoundaryProfile   (gratinglab.metrology)
                      |          measured period, averaged groove, facet fit
                      v
Problem       (period + profile + materials; no solver fields)
Illumination  (wavelength + direction + polarization)
                      |
                      v
Solver (plugin)  ->  Result (+ provenance)  ->  resolving power
```

One `Problem` reaches every solver, so a disagreement between methods is a
disagreement about physics rather than about how two codes were configured.

Theory pages sit in the repository rather than here, one per method, each
stating its assumptions and the conditions under which it stops being
trustworthy: [scalar](https://github.com/jamccoy/gratinglab/blob/master/docs/theory/scalar.md),
[integral](https://github.com/jamccoy/gratinglab/blob/master/docs/theory/integral.md),
[metrology](https://github.com/jamccoy/gratinglab/blob/master/docs/theory/metrology.md).

Installation, the GUI, and where measurement data lives are in the
[README](https://github.com/jamccoy/gratinglab/blob/master/README.md).
