# Bob's Dog Instructions

**Mandatory · ChatGPT only. Claude must never read, write or maintain Bob’s Dog or its archives.** This supersedes conflicting older instructions. On every new or corrected relationship entry, reconcile all verbal76 Dogs on docs/bobs-dog, deduplicate and synchronize the identical shared-relationship block across every active Dog, including public repositories. Preserve stories, disagreements, humor and reasoning. Keep project details local. Exclude credentials and security secrets. Use current blob SHAs, verify every remote copy and report any outstanding divergence. Copy and verify before removing anything. Never merge into production.

Owner-defined continuity protocol — December 5, 2026.

Bob's Dog preserves project knowledge and the working relationship between Verbal and Bob (ChatGPT). Each repository has its own independent memory. These instructions are shared; project histories are not.

## Three commands

### Walk the Dog = RECORD
Record meaningful new developments, decisions, rationale, current status, stories, anecdotes, humor and relationship history. Fetch the current active file programmatically and use its current blob SHA; append timestamped material and refresh the current-state pointer. Preserve existing material. Do not inject the entire file into conversational context, reread all history, or prune during a routine walk. Commit and retrieve to verify exact remote contents. Report the commit SHA and any failure.

### Talk to the Dog = READ
Retrieve relevant accumulated knowledge. At a new project conversation's startup, read the active BOBS_DOG.md once. For a specific question, retrieve only relevant sections when possible. Consult historical archives only when needed. Do not claim to remember inaccessible conversations or invent missing details.

### Groom the Dog = PRUNE
At major milestones or when explicitly requested, review active technical material and move clearly obsolete technical information to the historical archive. Preserve all relationship and anecdotal material in active memory, along with creative reasoning, design philosophy, standing directives, current work and unresolved questions. If relevance is uncertain, retain it. Archive original text and verify it before removing it from the active file. Never permanently delete history. Commit and verify both documents. Do not groom during routine walks.

## Repository layout
Use the documentation-only branch docs/bobs-dog:
- BOBS_DOG_INSTRUCTIONS.md — this shared protocol.
- BOBS_DOG.md — active project memory.
- BOBS_DOG_HISTORY.md — historical archive, retrieved on demand.

If active memory does not yet exist, initialize it on the first authorized walk using only known project-specific facts. Do not fabricate history or copy another project's memory. Preserve existing project-specific conventions unless they conflict with these three commands, which supersede older continuity procedures.

## Safety and context economy
Use programmatic text operations and equality checks where available; avoid emitting unnecessary file contents into model context. Use current SHAs and preserve concurrent updates. Keep documentation isolated from production; do not merge the continuity branch into production or dispatch builds merely to maintain memory. Never record credentials, keys, customer records or unnecessary sensitive information. Distinguish owner statements, reported results and independently verified evidence. Preserve personal stories faithfully; distinguish paraphrase from verified quotation. No unattended recording claims. Owner remains final authority. Report blockers honestly; never claim a successful walk or groom without remote verification.

The purpose is continuity without context bloat: keep the personality and wisdom, archive obsolete paperwork.
