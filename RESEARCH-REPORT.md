# Universal Intelligence Network: local-first intelligence and an initial offline inference study

**Saad Masood** · [ORCID 0009-0005-0796-7198](https://orcid.org/0009-0005-0796-7198)

Historical research milestone: **2026-12-04**. Retrospective public report, prepared 12 December 2026 (Asia/Karachi). The historical date is not the first public publication date. Archived report: https://doi.org/10.5281/zenodo.25108104.

## Abstract

UIN investigates accessible, independently operated AI with voluntary participation and local-first operation. This retrospective records an initial experiment on inference without network access, using an existing small pretrained model and local CPU inference software. Repeated-run reports support a limited feasibility milestone; strict prompt compliance remained low.

## Founding research direction

The project aims to reduce dependence on permanent centralized providers while respecting human dignity, user control and voluntary compute contribution. Network and model interoperability are research objectives rather than implemented guarantees. Access should not depend on compulsory payments, token incentives or compulsory personal-data sharing. Local operation should remain useful if peers are unavailable.

## Historical milestone and methodology

The development repository was established on 3 December 2026 UTC (4 December in Pakistan). The first offline inference acceptance milestone was recorded as met on 4 December 2026. Initial cloud model acquisition failed with HTTP 403; fixture tests did not establish inference. Follow-up runs used a cloud CPU with socket creation denied and a consumer laptop with operator-attested disconnection. These isolation conditions are not equivalent.

The baseline used llama.cpp b6500 and a quantized SmolLM2-1.7B-Instruct model (Q4_K_M), whose respective third-party licenses are unchanged. Each of four reports used four fixed prompts repeated three times. Values are taken from retained project documentation, not independently replicated or re-audited raw trials.

| Measurement | Cloud run 1 | Cloud run 2 | Laptop run 1 | Laptop run 2 |
|---|---:|---:|---:|---:|
| Completed trials | 12/12 | 12/12 | 12/12 | 12/12 |
| Strict rubric passes | 3/12 | 3/12 | 3/12 | 3/12 |
| Median first visible output (s) | 4.35 | 6.41 | 4.089 | 4.192 |
| Median decode rate (tokens/s) | 5.14 | 4.38 | 7.76 | 6.90 |

Strict compliance was 25% per environment, tied to four prompts and their rubric, not general accuracy. Output repeatability held within configurations but differed across platforms for one prompt. Laptop disconnection was operator-attested, not continuously monitored. Cloud isolation concerned a process on a connected host. Hardware and load differ, so no broad comparative speed claim follows.

## Limitations and further research

This establishes only a limited local-inference feasibility result, not a distributed network, newly trained foundation model, security guarantee or proof of anonymity. Later experiments, private governance and operational security mechanisms are outside this report. Further work should test independent local operation and consent-based delegation with verifiable evidence.

## Research contact and rights

[Public research discussions](https://github.com/saadmasoodalam/uin-public/discussions) · Confidential inquiries: dadastore.co@gmail.com.

Copyright © 2026 Saad Masood. Published research documentation is licensed under CC BY-NC-ND 4.0 (https://creativecommons.org/licenses/by-nc-nd/4.0/). All rights not expressly granted are reserved. Confidential implementations, unpublished research and patent rights are not licensed. Third-party materials retain their applicable licenses. Not independently peer reviewed.
