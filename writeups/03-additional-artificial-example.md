# Additional Artificial Example: HBAC Leakage

## Setup

This run is an additional analysis over the same bundled `/pldi25/example` sample app used in M0, not a separate artificial application. It switches from the M0 Stored XSS mode to HBAC/leakage mode and reuses the processed sample JAR:

```bash
/pldi25/example/target/example.jar
```

Evidence:

- Run ledger: `.agent-artifacts/runs/m2-additional-artificial.md`
- Raw transcript: `.agent-artifacts/evidence/m2/artificial-hbac/run-transcript.log`
- Output: `.agent-artifacts/evidence/m2/artificial-hbac/example-hbac-m2-pta-expected.txt`

## Command Or Interaction

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge reuse --run hbac --output-dir /pldi25/dbridge-source/src/test/resources/dbridge/reuse/ --fatjar-path /pldi25/example/target/example.jar --only-app true --app-package-prefix dbridge.example --app-entity-package-prefixes dbridge.example --output-filename example-hbac-m2 --options "cs:5-call;advanced:db; taint-config:/pldi25/dbridge-source/src/test/resources/dbridge/reuse/hbac-taint-config.yaml;"'
```

The command exited with status `0`.

## Input

The HBAC taint config marks `Transfer.genSecrete()` as a source and `Transfer.sink(Object)` as a sink:

- `.agent-artifacts/evidence/m2/artificial-hbac/input/hbac-taint-config.yaml`

The sample app stores the modeled secret in `Article.content`:

- `.agent-artifacts/evidence/m2/artificial-hbac/input/example-java/dbridge/example/Controller.java`
- `.agent-artifacts/evidence/m2/artificial-hbac/input/example-java/service/Transfer.java`

## Observed Result

DBridge reported:

```text
Detected 1 taint flow(s):
TaintFlow{<dbridge.example.Controller: long save(java.lang.String)>[3@L20] $r2 = invokestatic <service.Transfer: java.lang.String genSecrete()>(); -> <dbridge.example.Controller: void list(long)>[5@L28] invokestatic <service.Transfer: void sink(java.lang.Object)>(r4);/0}
```

The transcript also shows DBridge modeled SQL over the `ARTICLE` table, including `SELECT ... FROM ARTICLE ... WHERE ...` and `INSERT INTO ARTICLE (CONTENT, TITLE, ID) ...`.

## Vulnerability Interpretation

Observed fact: the tool reports that a modeled confidential value from `Transfer.genSecrete()` can flow into a persisted `Article`, be retrieved later, and reach the configured sink.

Practical meaning: this is the shape of a broken-access-control or leakage finding. A private value can cross a database boundary and reach a configured sink or potential exposure point. In a real application, this kind of report would direct a reviewer to check authorization conditions around the retrieval route and whether the sink is public or lower-confidentiality.

## Limitations

This is an artificial example. `Transfer.genSecrete()` and `Transfer.sink(Object)` are artifact models, not real authentication, authorization, or response-rendering APIs. The run demonstrates the workflow for HBAC-style analysis; it does not prove a real access-control vulnerability.

## Evidence

- Exit status: `.agent-artifacts/evidence/m2/artificial-hbac/exit-status.txt`
- Input snapshot: `.agent-artifacts/evidence/m2/artificial-hbac/input/`
- Output snapshot: `.agent-artifacts/evidence/m2/artificial-hbac/output/reuse-dir/`
- Key output copy: `.agent-artifacts/evidence/m2/artificial-hbac/example-hbac-m2-pta-expected.txt`
