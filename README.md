# Levine's two-player hat problem: computational accompaniment

Repository: <https://github.com/sheilman77/levine_hat_problem>

This distribution accompanies **Levine's two-player hat game: the best upper
bound obtained**. The report states the computer-assisted upper bound

\[
\frac{7}{20}\le V_2\le\frac{449}{1280}=0.35078125.
\]

The theorem depends on the analytic reduction in the manuscript and the
finite certificate included here. The sharp unrestricted upper bound `0.35`
and an unrestricted upper bound below `0.3501` remain unproved by this work.
The restricted results and local-method obstructions in the continuation
have the separate hypotheses described in the manuscript.

## Contents

| Path | Contents |
|---|---|
| `manuscript/` | Updated, self-contained LaTeX source and compiled PDF, including the public references and OpenAI grant acknowledgment. |
| `certificates/global/` | Complete unchanged contents of the original global certificate: source programs, finite classification, retained closures, recursive components, exceptional-family dependency archives, manifests, and historical evidence. |
| `certificates/continuation/` | Complete unchanged continuation package: restricted-result checks, six-sign obstruction, quartet capture component, strengthened EAA premise, and method-limit checks. |
| `validation/` | Receipts and selected logs from the checks actually rerun while preparing this distribution. |
| `PROVENANCE.json` | Original archive hashes, manifest identities, and the mapping to these directories. |
| `release_manifest.json` | SHA-256 hashes and sizes of the distributed files. |
| `tools/verify_release.py` | Standard-library integrity check of this distribution. |
| `REPRODUCING.md` | Requirements, exact commands, and the scope of each verification mode. |

The original global archive is supplied **extracted**. Its nested dependency
ZIP files remain intact because their exact bytes are part of the certificate.
Every file in both frozen certificate trees matches its source archive.
Their earlier manuscripts and receipts remain as historical provenance;
the current consolidated manuscript is the one in `manuscript/`.

## First checks

Use Python 3.10 or later, with assertions enabled. From the repository root:

```sh
python3 tools/verify_release.py
python3 certificates/global/verify.py --output-dir work/global_audit
```

The first command checks file integrity. The second freshly audits the
archived global certificate, exact interfaces, retained closures, and transfer
arithmetic. A successful global receipt has status
`PASS_COMPLETE_GLOBAL_CERTIFICATE`, with
`fresh_arithmetic_components: false` and `full_traversal_replay: false`.
This mode does **not** traverse every original search tree.

See [REPRODUCING.md](REPRODUCING.md) for fresh continuation enumerations,
global component arithmetic, and the separate full-search modes. Each
verification run needs a new or empty output directory. Keep output outside
the frozen certificate trees. In particular, run the two small continuation
scripts in a working copy because they overwrite adjacent receipt files.

## Checks rerun for this distribution

The supplied validation evidence records:

- the default complete global integration audit;
- the restricted cyclic-response and rational-constant checks;
- the six-sign obstruction calculation;
- the full enumeration of 372,939 quartet prototypes and the twelve
  compatibility enumerations;
- the strengthened EAA calculation over 23,936 patterns and 2,371,584
  physical colorings, together with the small method-limit checks.

The global classification and recursive coupling trees were not all rerun
during packaging. Their completed historical evidence is included and
checked by the default integration audit. This distribution is not a
proof-assistant formalization.

## Uploading this distribution

Extract the download ZIP first, then copy **the contents of its
`levine_hat_problem/` folder** into the repository root. Use Git or GitHub
Desktop to commit and push the extracted files. The largest included file is
the unchanged second-five dependency archive, 72,572,543 bytes (about
69.2 MiB). It exceeds GitHub's 25 MiB browser-upload limit but is below the
100 MiB limit for ordinary Git files. Git may warn about files above 50 MiB.
The outer download ZIP is a transport container and should not itself be
committed as a repository file.

For an already cloned repository, after copying the extracted contents:

```sh
git add README.md REPRODUCING.md ACKNOWLEDGMENTS.md .gitignore .gitattributes
git add PROVENANCE.json release_manifest.json tools manuscript certificates validation
git commit -m "Add manuscript and computational certificates"
git push -u origin main
```

The supplied `.gitattributes` disables automatic line-ending conversion so
that Git checkouts preserve the certificate hashes on all platforms.
These are handoff instructions; preparing the package does not upload it.
GitHub documents its size limits at
<https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github>.

## Funding acknowledgment

This work was supported by a grant from OpenAI providing a complimentary
GPT Pro subscription. The subscription supported the ChatGPT-assisted
research, code development, and computational work reported in the manuscript.

## References and provenance

The manuscript contains the full bibliography, including Frédéric Ruget's
HAL paper and Yang Song's public GitHub note. Song's reported unrestricted
bound `17/48` is distinguished from this package's `449/1280` result and
its certificate dependencies. The manuscript also distinguishes reported
computations, independent checks, and exploratory lower bounds for hint games.

No new software license is asserted by this packaging step. Existing notices
within the frozen sources and dependency archives are preserved.
