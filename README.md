# The Stability Envelope™

**Original research by Barbara Roy**  
**Research focus:** AI systems architecture, inference stability, internal-state dynamics, drift, and systems-level governance.

The Stability Envelope™ research framework examines the conditions under which an AI system's internal state and trajectories remain stable, become fragile, or drift beyond a defined boundary. It distinguishes the **inference-side Stability Envelope**, concerned with sequential state evolution, from the **systems-level Stability Envelope**, concerned with bounded state space, architectural stability, and boundary-preserving dynamics.

## Inference Stability: Stable Latent Propagation (SLP)

The paper *A Stability Envelope Is All You Need: A structural correction to the transformer inference model* develops inference as a stability-bounded, path-dependent process rather than simply a static readout of fixed weights.

**Stable Latent Propagation (SLP)** characterizes whether internal state remains coherent as one inference step conditions the next. The inference Stability Envelope™ defines the bounded region within which sequential state evolution remains stable. The object of analysis shifts from stability within or of a representation to **stability of the model's evolving internal state trajectory itself**.

**Updated paper:** [Version 6, Zenodo record 24916964](https://<scrubbed-url-domain>/records/24916964).

## Four diagrams in Version 6

1. **Progression of the Stability Object** — Figure 1, page 6.
2. **Fixed Weights and the Inference Stability Asymmetry** — Figure 2, page 8.
3. **Stable Latent Propagation Across Sequential Inference** — Figure 3, page 11.
4. **State–Behavior Feedback Loop** — Figure 4, page 12.

See the [Version 6 update and figure descriptions](publications/Stability-Envelope-Inference-v6-update.md) and the [diagrams directory](diagrams/). The paper is the authoritative source for the figures and their captions.

## The Four-Part Stability Envelope™ Canon

- **Part I — Inference Mechanism:** Stable Latent Propagation (SLP), sequential path dependence, and inference-side stability boundaries.
- **Part II — Systems-Level Architecture and Formalism:** bounded state space, boundary-preserving dynamics, drift, and constrained reachability.
- **Part III — Unified Architectural and Governance Ontology:** loss, pressure, geometry, topology, traversal, state, drift, and architectural governance.
- **Part IV — Regulatory Operationalization:** Stability Envelope AI Safety Compliance Standard™ (SERS 1.0), including testing, telemetry, evaluation, and compliance.

See [publications](publications/) for related research records and papers.

## Separate related technology: ClarityOS™

ClarityOS™ is a related but distinct patent-pending cognitive governance architecture for agentic AI systems. Its dedicated repository and README are now located at [AICognitiveFrontier/clarity-os](https://<scrubbed-url-domain>/AICognitiveFrontier/clarity-os). ClarityOS material is not the homepage of this Stability Envelope™ research repository.

© 2026 Barbara Roy. The Stability Envelope™. All rights reserved.
