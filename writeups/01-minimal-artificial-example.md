# Minimal Artificial Stored-XSS Example

## Setup

This run used DBridge from the Zenodo artifact `10.5281/zenodo.15171408`, loaded from the verified `dbridge-image.tar.gz` Docker image. The bundled sample app lives at `/pldi25/example` inside the container.

Evidence:

- Source inventory: `.agent-artifacts/research/source-inventory.md`
- Tool notes: `.agent-artifacts/research/tool-notes.md`
- Docker/setup logs: `.agent-artifacts/evidence/m0/docker-load.log` and `.agent-artifacts/evidence/m0/container-setup.log`

The sample was built and converted to DBridge's expected processed fat-JAR input:

```bash
docker run -d --name dbridge-m0 dbridge:v1
docker exec dbridge-m0 bash -lc 'cd /pldi25/example && ./mvnw package'
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./process-fatjar.sh /pldi25/example/target/example-1.0.jar /pldi25/example/target/example.jar'
```

Both build steps completed successfully. The processed input was `/pldi25/example/target/example.jar`.

## Command Or Interaction

I ran the artifact's documented reusable Stored XSS analysis command:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge reuse --run xss --output-dir /pldi25/dbridge-source/src/test/resources/dbridge/reuse/ --fatjar-path /pldi25/example/target/example.jar --only-app true --app-package-prefix dbridge.example --app-entity-package-prefixes dbridge.example --output-filename example-xss --options "cs:5-call;advanced:db; taint-config:/pldi25/dbridge-source/src/test/resources/dbridge/reuse/xss-taint-config.yaml;"'
```

The command exited with status `0`.

## Input

The relevant sample source is captured under `.agent-artifacts/evidence/m0/input/`.

In `Controller.java`, `save(String title)` creates an `Article`, assigns `title` to the entity, persists it through JPA, and returns the generated ID. Later, `list(long id)` loads an `Article` with `EntityManager.find(...)` and passes the loaded object to `Transfer.sink(article)`.

The taint config for this run marks `service.Transfer.sink(java.lang.Object)` argument 0 as the sink. The example source and taint config are saved at:

- `.agent-artifacts/evidence/m0/input/example-java/dbridge/example/Controller.java`
- `.agent-artifacts/evidence/m0/input/example-java/dbridge/example/Article.java`
- `.agent-artifacts/evidence/m0/input/xss-taint-config.yaml`

## Observed Result

DBridge completed the analysis and wrote:

- `.agent-artifacts/evidence/m0/output/reuse-dir/example-xss-pta-expected.txt`

The key output was:

```text
Detected 1 taint flow(s):
TaintFlow{dbridge.example.Controller save() : param[0][-1@L-1]  null(); -> <dbridge.example.Controller: void list(long)>[5@L28] invokestatic <service.Transfer: void sink(java.lang.Object)>(r4);/0}
```

The transcript also shows DBridge modeled the JPA persistence and lookup as SQL over the `ARTICLE` table:

```text
SQL: INSERT INTO ARTICLE (CONTENT, TITLE, ID) VALUES (SLOT0, SLOT1, SLOT2)
SQL: SELECT ARTICLE0_.ID AS ID1_0_0_, ARTICLE0_.CONTENT AS CONTENT2_0_0_, ARTICLE0_.TITLE AS TITLE3_0_0_ FROM ARTICLE ARTICLE0_ WHERE ARTICLE0_.ID=SLOT0
```

Full transcript: `.agent-artifacts/evidence/m0/xss-run-transcript.log`.

## Vulnerability Interpretation

Observed fact: DBridge reports one taint flow from parameter 0 of `Controller.save(String)`, the `title` input, to the configured sink call in `Controller.list(long)`.

Security interpretation: this matches the stored-XSS pattern described in the PLDI paper and artifact README. A value enters through one request, is stored in a database-backed entity, is retrieved later, and reaches an output-like sink. In a real web app, that pattern matters because attacker-controlled HTML or JavaScript stored in a database can execute when another user views the affected page.

This M0 run demonstrates how the tool can find that vulnerability pattern: DBridge connects the Java source-level parameter, JPA persistence, generated SQL/database abstraction, later JPA retrieval, and sink call into one reported path.

## Limitations

This is an artificial bundled example, not an independently validated real vulnerability. The sink is the artifact's `Transfer.sink(Object)` model rather than a real template engine or HTTP response writer. I did not deploy the app, render a browser page, or prove JavaScript execution.

For a real vulnerability claim, a human would still need to verify route reachability, authentication, stored payload control, sanitization/output encoding, and whether the sink actually renders attacker-controlled content in an executable browser context.

## Evidence

- Run ledger: `.agent-artifacts/runs/m0-minimal-artificial.md`
- Raw command transcript: `.agent-artifacts/evidence/m0/xss-run-transcript.log`
- Exit status: `.agent-artifacts/evidence/m0/xss-exit-status.txt`
- Input snapshot: `.agent-artifacts/evidence/m0/input/`
- Output snapshot: `.agent-artifacts/evidence/m0/output/reuse-dir/`

