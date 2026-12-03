# Design notes

## Row conservation

For each known source row, record exactly one disposition under an independent review decision. Keep the original file and reference stable identities so that omissions and replacements can be detected. A case correction must explain changes to quantity or unit.

## Issuance and consistency

Treat the reviewed version as an input to issuance. Recheck permissions, expected version and effective catalog terms at the decision boundary. If terms change, ask for a new review. When two requests try to advance the same version, only one should commit. Retries for an already issued revision should resolve to the original result.

## Evidence boundaries

Source bytes, reviewed terms and exported bytes answer different questions. Separate a file-served state from an import receipt with matching rows, amount and revision. The walkthrough uses an illustrated destination. It leaves customer deployment and integration outside its scope.
