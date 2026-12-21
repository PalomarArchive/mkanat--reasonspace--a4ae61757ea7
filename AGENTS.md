# ReasonSpace

Run `lake build` and `lake test` after changing proofs. Keep the assumptions,
conclusions, and dependency checks in the audit aligned with the paper.

Run `python3 tools/proof_index.py` after moving declarations. When adding a
paper link, register its caption and declaration in `proof-index.tsv`.
After publishing the change, update the submodule in the axioms repository
and follow its instructions to refresh the paper links.
