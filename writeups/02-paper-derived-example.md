# Paper-Derived Example: JavaQuarkBBS Stored XSS

## Setup

This example reproduces a paper-linked DBridge security run: RQ4 Stored XSS analysis for JavaQuarkBBS. The PLDI paper reports in Section 6.4 / Table 3 that DBridge identified 19 Stored XSS findings for JavaQuarkBBS and that all 19 were verified by the paper authors.

For a concise source trail for those counts, see the Section 6.4 / Table 3 discussion in `docs/paper-summary.md` and the retained paper source recorded in `.agent-artifacts/research/source-inventory.md`.

The run used the DBridge Docker artifact already loaded as `dbridge:v1` and the existing `dbridge-m0` container from M0.

Evidence:

- Paper grounding: `docs/paper-summary.md`
- Candidate inventory: `.agent-artifacts/research/paper-example-inventory.md`
- Run transcript: `.agent-artifacts/evidence/m1/rq4-javaquarkbbs-xss-transcript.log`
- Output file: `.agent-artifacts/evidence/m1/output/rq4-static/xss/JavaQuarkBBS-xss-pta-expected.txt`

## Command Or Interaction

I ran the artifact's targeted RQ4 command:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge rq4 --run xss --app JavaQuarkBBS'
```

I also ran the artifact's RQ4 result printer to capture the summary table:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge rq4 --print-result'
```

The JavaQuarkBBS XSS command exited with status `0` and JUnit reported `OK (1 test)`.

## Input

The artifact's RQ4 test class is saved at:

- `.agent-artifacts/evidence/m1/input/rq4/JavaQuarkBBSTest.java`

It enables the XSS analysis for `RealWorldApp.BBS`, filters admin sources, and invokes DBridge on `AppPaths.JavaQuarkBBS_XSS_WHOLE` with:

```text
cs:1-obj;advanced:db;taint-config:src/test/resources/dbridge/config/rq4/xss-taint-config.yml
```

Additional input evidence:

- Taint config: `.agent-artifacts/evidence/m1/input/rq4/xss-taint-config.yml`
- Paper/artifact real-path list: `.agent-artifacts/evidence/m1/input/rq4/JavaQuarkBBS-xss-real.txt`
- Abstract XSS harness: `.agent-artifacts/evidence/m1/input/rq4/AbstractXssExpTest.java`

## Observed Result

DBridge wrote:

- `.agent-artifacts/evidence/m1/output/rq4-static/xss/JavaQuarkBBS-xss-pta-expected.txt`

The output begins:

```text
Detected 19 taint path(s):
```

The 19 paths include examples such as:

```text
<com.quark.rest.controller.PostsController: com.quark.common.dto.QuarkResult CreatePosts(com.quark.common.entity.Posts,java.lang.String,java.lang.Integer)> -> <com.quark.rest.controller.PostsController: com.quark.common.dto.QuarkResult lambda$GetPostsDetail$2(java.lang.Integer,int,int)>
<com.quark.rest.controller.ReplyController: com.quark.common.dto.QuarkResult CreateReply(com.quark.common.entity.Reply,java.lang.Integer,java.lang.String)> -> <com.quark.rest.controller.PostsController: com.quark.common.dto.QuarkResult lambda$GetPostsDetail$2(java.lang.Integer,int,int)>
```

The RQ4 summary printer also reported:

```text
JavaQuarkBBS            19         19
```

under the XSS columns `#identified` and `#verified`; the `#verified` column is the paper/artifact authors' validation result, not a new browser/exploit validation performed in this run.

## Vulnerability Interpretation

Observed fact: the artifact reproduced 19 DBridge taint paths for JavaQuarkBBS under the Stored XSS RQ4 configuration.

Paper connection: this matches the paper's Table 3 count for JavaQuarkBBS Stored XSS. In the paper's model, Stored XSS means attacker-controlled input is stored in the database and later reaches a rendering/output sink. DBridge demonstrates the vulnerability-finding workflow by statically connecting web/API sources, database-backed entity state, generated SQL/database value flow, later retrieval, and sink methods.

What was reproduced: the static DBridge RQ4 result for JavaQuarkBBS, including the 19 reported paths and the artifact's printed summary count.

What was not reproduced: browser-level exploit execution, deployment of JavaQuarkBBS, or independent validation of each path as executable JavaScript. The paper says the authors verified these 19; this M1 run confirms the artifact can regenerate the static analysis output associated with that author-validated paper row.

## Limitations

The run relies on the artifact's preconfigured JavaQuarkBBS input and taint model. The output is static-analysis evidence, so a security engineer should still inspect route reachability, authentication, sanitization, output encoding, and actual rendering context before making an independent vulnerability claim.

The paper also notes Stored XSS false positives can arise from imprecise sink selection and lack of front-end page analysis. That limitation is less severe for this specific paper row because the authors report all 19 JavaQuarkBBS paths as verified, but this reproduction did not redo that manual/exploit validation.

## Evidence

- Structured run ledger: `.agent-artifacts/runs/m1-paper-derived.md`
- Raw run transcript: `.agent-artifacts/evidence/m1/rq4-javaquarkbbs-xss-transcript.log`
- Exit status: `.agent-artifacts/evidence/m1/rq4-javaquarkbbs-xss-exit-status.txt`
- RQ4 summary output: `.agent-artifacts/evidence/m1/rq4-print-result.log`
- Input snapshot: `.agent-artifacts/evidence/m1/input/rq4/`
- Output snapshot: `.agent-artifacts/evidence/m1/output/rq4-static/`
