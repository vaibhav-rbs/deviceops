# DeviceOps specifications v1.1

Read [MASTER_SPEC.md](MASTER_SPEC.md) and the requested chapter in `chapters/` from the same commit. The master defines the authoritative shared baseline, mentor contract, dependency gates and handoff. Chapters 01–19 are sequential; no advancement without verified PASS and learner approval. The master contains the chapter index.

## Setup and handoff
- Initialize `project/STATE.md` from `templates/STATE.md`, and maintain `project/adr/`, `project/evidence/` and `docs/chapters/`. Chapter 01 allows an empty initial state.
- Use one conversation per chapter or continuation subtopic. Supply sanitized state and prerequisite evidence if repository access is unavailable; never share secrets or proprietary material.
- If blocked, remediate prerequisites. If ready, answer the first design exercise; implement and test one task at a time.
- Review all acceptance checks and interview evidence; explicitly approve only when adequate evidence exists. Commit code and evidence, then record the commit or tag in a separate manifest checkpoint.
- Open a fresh conversation for the next chapter only after PASS. Calendar targets are provisional; optional stretch work does not waive mandatory gates.

Cloud spending approval is mandatory before provisioning; real AWS evidence is required where specified. Publication in Chapter 19 requires owner approval. A reported PASS is not independent certification. Distinguish inspected, executed and learner-provided evidence. Specifications do not establish implementation completion.
