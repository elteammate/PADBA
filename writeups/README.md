# DBridge Vulnerability-Discovery Writeups

This directory collects evidence-backed examples for the PLDI 2025 DBridge artifact from "Pointer Analysis for Database-Backed Applications". DBridge is a static analysis for Java database-backed applications. It builds Java-to-database value flows across Java code, database frameworks such as JPA/Spring Data JPA, SQL/database abstractions, and later Java objects or response-like sinks.

## Writeups

1. [Minimal Artificial Stored-XSS Example](./01-minimal-artificial-example.md)
   - Uses the bundled `/pldi25/example` app through DBridge's `reuse --run xss` workflow.
   - Demonstrates a stored-XSS-shaped flow from request input through persistence and retrieval to a configured sink.

2. [Paper-Derived JavaQuarkBBS Stored XSS](./02-paper-derived-example.md)
   - Reproduces the paper/artifact RQ4 JavaQuarkBBS Stored XSS static result.
   - DBridge reports 19 taint paths. The paper/artifact authors report the corresponding 19 as verified; this work did not independently replay browser exploits.

3. [Additional Artificial HBAC Leakage](./03-additional-artificial-example.md)
   - Uses the bundled sample app with DBridge's `reuse --run hbac` workflow.
   - Demonstrates a different vulnerability class: confidential data flowing through a persisted entity to a configured sink.

4. [Real-World SpringBlog HBAC](./04-real-or-realistic-example.md)
   - Reproduces the paper/artifact RQ4 SpringBlog HBAC static result.
   - DBridge reports 3 HBAC/leakage flows. The paper/artifact authors report 2 verified; this work did not independently replay HTTP exploits.

5. [External Open Source Callicoder Easy Notes](./05-external-open-source-example.md)
   - Tries DBridge on a real Spring Boot + Spring Data JPA REST repository not included in the paper examples.
   - Shows successful endpoint, repository-injection, and SQL modeling after documented compatibility shims; no XSS finding is claimed for the REST JSON surface.

## Supporting Documents

- [Paper summary](../docs/paper-summary.md): concise technical summary of DBridge's method, evaluation, vulnerability classes, and limitations.
- `.agent-artifacts/research/source-inventory.md`: source URLs, local artifacts, and checksums.
- `.agent-artifacts/research/example-coverage.md`: comparison matrix across the examples.
- `.agent-artifacts/runs/`: structured run ledgers for each reproduced example.
- `.agent-artifacts/evidence/`: raw transcripts, inputs, outputs, and exit statuses.

## Reproduction Prerequisites

The runs were performed in `/ws` on Linux with Docker available. The artifact README lists x86_64 Linux, more than 16 GB RAM, more than 50 GB disk, and Docker as prerequisites. In this workspace, the DBridge Docker image was downloaded from Zenodo, checksum-verified, loaded as `dbridge:v1`, and run as container `dbridge-m0`.

The most important setup commands are:

```bash
docker load --input .agent-artifacts/research/sources/dbridge-image.tar.gz
docker run -d --name dbridge-m0 dbridge:v1
```

The artificial reuse examples also need the bundled sample app built and processed:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25/example && ./mvnw package'
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./process-fatjar.sh /pldi25/example/target/example-1.0.jar /pldi25/example/target/example.jar'
```

## How To Read The Results

Each writeup separates observed DBridge output from security interpretation. A DBridge taint path is static evidence that a source can reach a sink through Java/database interactions. It is not, by itself, proof of exploitability. For real applications, a reviewer should still verify route reachability, authentication and authorization checks, sanitization or output encoding, front-end rendering behavior, and whether the sink is actually public or security-sensitive.

The paper/artifact author verification counts are cited as paper context. This workspace reproduced static tool outputs and recorded evidence; it did not independently validate browser JavaScript execution or HTTP access-control exploits.
