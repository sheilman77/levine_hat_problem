# Reproducing the computational checks

All commands below start from the repository root unless stated otherwise.
Use Python 3.10 or later with assertions enabled: do not use `python -O`, and
unset `PYTHONOPTIMIZE`. The main default audit uses the standard library.
Commands assume a POSIX shell; Windows users can use WSL for C++ replays.

## 1. Integrity of the release

```sh
python3 tools/verify_release.py
```

This verifies every file listed in `release_manifest.json`, including both
frozen certificate trees, the current manuscript, and the new validation
receipts. It does not execute mathematical searches. The manifest excludes
itself and any later contents of `.git/`, `work/`, or `__pycache__/`.

The historical manifests inside the certificate trees are unchanged and
are checked by their original verifiers. Preserve those trees exactly.
Historical absolute paths in receipts identify the environments of earlier
runs; use the portable wrapper entry points below rather than replaying a
historical command string literally.

## 2. Global integration audit

```sh
python3 certificates/global/verify.py --output-dir work/global_audit
```

Requirements: Python 3.10+, standard library, and sufficient disk space for
the inherited archives to be extracted into the output directory. Allow
several gigabytes of free working disk space.

Expected final file:

```text
work/global_audit/verification_receipt.json
```

Expected status and scope:

```json
{
  "status": "PASS_COMPLETE_GLOBAL_CERTIFICATE",
  "fresh_arithmetic_components": false,
  "full_traversal_replay": false,
  "classification_rank_input_origin": "archived_premises_only"
}
```

This mode checks all global manifest entries, manuscript binding, complete
archived classification coverage, retained closures, recursive component
interfaces, nonrecursive-family coverage, the capture interface, and exact
global transfer arithmetic. It does not regenerate the whole rank array or
repeat every classification and coupling traversal.

## 3. Continuation arithmetic in a working copy

The two small scripts overwrite adjacent receipt JSON files. Make a fresh
copy before running them:

```sh
python3 -c "from pathlib import Path; import shutil; Path('work').mkdir(exist_ok=True); shutil.copytree('certificates/continuation', 'work/continuation')"
python3 work/continuation/verify_new_results.py
python3 work/continuation/verify_global_vector_obstruction.py
```

The destination `work/continuation` must not already exist. For another run,
use a new directory name. These checks require only the standard library.
They verify the restricted-result arithmetic and the six-sign obstruction;
their conclusions are the scoped results in the appendices, not an
unrestricted `0.35` or sub-`0.3501` theorem.

## 4. Full quartet and strengthened EAA replays

The quartet replay recompiles C++17 source. The EAA replay needs NumPy.
Use a C++17-capable `g++` and a Python environment containing NumPy.

```sh
python3 certificates/continuation/inherited_capture/verify_capture.py --full --output-dir work/quartet_replay
python3 certificates/continuation/inherited_supplement/verify.py --eaa --work work/supplement_replay
```

Expected receipts:

- `work/quartet_replay/receipt.json`, with
  `full_quartet_replay: true`;
- `work/supplement_replay/verification.json`, with
  `eaa_full_case_replay: true`.

The first enumerates 372,939 quartet prototypes and all twelve compatibility
families. The second enumerates 23,936 EAA patterns and 2,371,584 physical
colorings, and reruns the supplementary method-limit checks. The corresponding
fresh packaging receipts are in `validation/`.

The strengthened EAA inequality belongs to the restricted coarsening result.
It is not required by the global `449/1280` proof, which uses the original
decoder range. Both the analytic transfer and the other finite premises
remain necessary for the unrestricted theorem.

## 5. Fresh global component arithmetic

```sh
python3 certificates/global/verify.py --components --star-components-by-depth --output-dir work/global_components
```

This mode needs NumPy, `g++` with C++17, and a POSIX x86-64 environment with
SSE2 and AVX2 support for the inherited optimized kernels. The original
README recommends at least 5 GB available memory and several gigabytes of
working disk. The depth-by-depth star option lowers the largest star C14
allocation but does not remove the other component requirements.

This mode recompiles kernels and replays the independent arithmetic
components, regenerates the Fano catalogue, replays two complete
classification trees, runs the full quartet decoder, and checks the inherited
exceptional families. It still does not replay every global search tree.
The original README documents optional pinned-hash rank and catalogue caches.

## 6. Complete search traversals

These can take many hours. They were not rerun in preparing this distribution.
Read `certificates/global/README.md` and the relevant component README before
running them. Example commands, using distinct output directories:

```sh
python3 certificates/global/components/classification/verify.py --catalogue --replay all --jobs 4 --work work/full_classification
python3 certificates/global/components/recursive_129/verify.py --full --workers 2 --output-dir work/full_recursive_129
python3 certificates/global/components/recursive_517/verify.py --full --workers 2 --output-dir work/full_recursive_517
python3 certificates/global/components/capture/verify_capture.py --full --output-dir work/full_global_capture
```

The `recursive_517` component is the intermediate `1797/5120` stage;
`recursive_129` is the stronger component used for `449/1280`. The original global audit
also checks their integration and binding to the historical manuscript.

The three exceptional-family archives in `certificates/global/dependencies/`
have their own complete-replay commands. The global default audit extracts
them into `work/global_audit/dependencies/`. Follow each extracted README
for its full traversal. Do not replace a full traversal by an archived receipt
check when reporting what was reproduced.

## 7. Building the current manuscript

The current `.tex` is self-contained. Use a TeX installation with the packages
listed in its preamble. For example:

```sh
cd manuscript
latexmk -pdf levine_best_upper_bound_research_report.tex
```

Alternatively, the supplied PDF was built with Tectonic:

```sh
tectonic levine_best_upper_bound_research_report.tex
```

Rebuilding can change PDF bytes and therefore the release-integrity manifest.
The original certificate's historical proof and build-binding files are
separate and must remain unchanged for its frozen-manifest audit.
