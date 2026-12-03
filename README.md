# Quote-to-order workflow

**An engineering case study in accounting for each requested line**

A quote can contain valid prices and still omit an item the buyer requested. This showcase illustrates how to preserve source rows through review, quote issuance and a controlled file handoff.

[Watch the 39-second walkthrough](demo/primary-39s.mp4) · [Read the transcript](demo/transcript.md) · [Read the six-panel carousel as text](docs/carousel-text.md)

## The example

A fictional request contains two lines. One arrives in pieces while the catalog expects boxes. The case is held for an independent reviewer, who corrects the unit and records an explicit decision for both lines. The issuer uses the reviewed version to produce a net quote of **USD 22.00**. File delivery and a simulated destination receipt are shown separately.

```mermaid
flowchart LR
  A[Receive two lines] --> B[Hold a unit mismatch]
  B --> C[Review both source rows]
  C --> D[Issue the reviewed quote]
  D --> E[Serve the verified file]
  E --> F[Record a separate simulated receipt]
```

[Synthetic input and reviewed input](demo/README.md) · [Design notes](docs/design-notes.md)

## Evidence and contribution

An independent engineering audit reviewed RC3. The available RC4 evidence records local Windows engineering acceptance and replay of selected audit scenarios. A separate independent review examined the portfolio files and their claims. [Evidence and contributions](docs/evidence-and-contributions.md)

This portfolio includes new diagrams and fictional data. The video is an illustrated workflow. The private application and its assessment material are retained separately.
