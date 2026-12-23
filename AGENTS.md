# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

IAM Integration composes the four independent IAM owners and owns only its coordination and technical checkpoints, not member domain data. Apply the directed authority model and recovery boundaries in the conceptual design. Preserve existing public interfaces until a compatible migration is agreed. The existing contract is legacy; target readiness and unresolved provider obligations are recorded in RECONCILIATION.md. Never introduce private member imports or host-owned reusable IAM adapters.
