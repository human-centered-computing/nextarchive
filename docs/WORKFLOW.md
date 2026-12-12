# NextArchive · Retention and authorized retrieval

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Module page](../README.md)

Proposed workflow. This repository contains documentation; it does not verify a running service, automation or production deployment.

Preserve an authorized record with minimum necessary data, traceable origin and a retention rule. Retrieval is scoped; disposition is not automatic.

![Retention and authorized retrieval](../assets/workflow.en.svg)

## Steps

1. Identify the record, responsible role, authoritative version, source and intended audience. Do not copy raw restricted data into public records.
2. Resolve the applicable retention schedule and any known preservation hold. If policies conflict, flag the conflict; do not infer a deletion right from expiry.
3. Preserve the authorized version and minimum necessary metadata. Record the link to its origin and the relevant retention rule.
4. For retrieval, verify requester access and permitted purpose. Log the retrieval event without duplicating restricted content.
5. At review, document the applicable rule and holds. Route a disposition proposal to the authorized human; only act after that decision under the applicable procedure.

## Stop condition

Do not dispose of records with an unresolved hold, unknown retention rule, or missing human authorization.

## Proposed acceptance checks

- A hold or uncertain policy always prevents automatic disposition.
- An unauthorized requester receives neither the record nor unnecessary private metadata.
- An authorized reviewer can trace the preserved version, rule and documented outcome.

Reviewed source: [`main` README](https://github.com/human-centered-computing/nextarchive/blob/daf80d5a355393f95eb396e80e60ea1a2134ccc4/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextArchive).
