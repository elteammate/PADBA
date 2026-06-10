# Real-World Example: SpringBlog HBAC

## Setup

This run uses DBridge's RQ4 HBAC analysis on SpringBlog, a real-world blogging application from the PLDI paper evaluation. The paper's Section 6.4.2 describes an HBAC case study in SpringBlog, and Table 3 reports 3 identified HBAC paths with 2 verified by the paper/artifact authors.

For a concise source trail for those counts, see the Section 6.4 / Table 3 summary in `docs/paper-summary.md` and the retained paper source recorded in `.agent-artifacts/research/source-inventory.md`.

Evidence:

- Run ledger: `.agent-artifacts/runs/m2-real-or-realistic.md`
- Raw transcript: `.agent-artifacts/evidence/m2/springblog-hbac/run-transcript.log`
- Output: `.agent-artifacts/evidence/m2/springblog-hbac/SpringBlog-row-leakage-pta-expected.txt`
- RQ4 summary: `.agent-artifacts/evidence/m2/rq4-print-result.log`

## Command Or Interaction

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge rq4 --run hbac --app SpringBlog'
```

I also captured the artifact's summary table:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge rq4 --print-result'
```

The SpringBlog HBAC command exited with status `0` and JUnit reported `OK (1 test)`.

## Input

The artifact test class is:

- `.agent-artifacts/evidence/m2/springblog-hbac/input/rq4/SpringBlogTest.java`

It enables row leakage analysis for `RealWorldApp.SPRING_BLOG` and runs DBridge with:

```text
cs:10-call;advanced:db;taint-config:src/test/resources/dbridge/config/rq4/leakage-taint-config.yml
```

Additional input evidence:

- Taint config: `.agent-artifacts/evidence/m2/springblog-hbac/input/rq4/leakage-taint-config.yml`
- Paper/artifact verified-list file: `.agent-artifacts/evidence/m2/springblog-hbac/input/rq4/SpringBlog-real-leakage.txt`
- HBAC test harness: `.agent-artifacts/evidence/m2/springblog-hbac/input/rq4/AbstractHbacExpTest.java`

## Observed Result

DBridge reported:

```text
Detected 3 taint flow(s):
TaintFlow{<service.LeakageTest: void test()>[12@L47] $r2 = invokestatic <service.Transfer: java.lang.String genSecrete()>(); -> <com.raysmond.blog.controllers.HomeController: java.lang.String index(int,org.springframework.ui.Model)>[15@L28] invokeinterface model.<org.springframework.ui.Model: org.springframework.ui.Model addAttribute(java.lang.String,java.lang.Object)>(%stringconst2, $r4);/1}
TaintFlow{<service.LeakageTest: void test()>[12@L47] $r2 = invokestatic <service.Transfer: java.lang.String genSecrete()>(); -> <com.raysmond.blog.controllers.PostController: java.lang.String showPost(java.lang.String,org.springframework.ui.Model,com.raysmond.blog.models.support.PostType)>[31@L74] invokeinterface model.<org.springframework.ui.Model: org.springframework.ui.Model addAttribute(java.lang.String,java.lang.Object)>(%stringconst3, r17);/1}
TaintFlow{<service.LeakageTest: void test()>[12@L47] $r2 = invokestatic <service.Transfer: java.lang.String genSecrete()>(); -> <com.raysmond.blog.controllers.TagController: java.lang.String showTag(java.lang.String,int,org.springframework.ui.Model)>[29@L54] invokeinterface model.<org.springframework.ui.Model: org.springframework.ui.Model addAttribute(java.lang.String,java.lang.Object)>(%stringconst4, $r7);/1}
```

The RQ4 summary table reports SpringBlog HBAC as `3` identified and `2` verified. The verified count is the paper/artifact authors' validation result, not a new exploit validation performed here.

## Vulnerability Interpretation

Observed fact: DBridge found 3 SpringBlog HBAC/leakage flows from the configured private-data source to Spring MVC model sinks.

Why it matters: the paper describes HBAC as private data flowing to a low-confidentiality sink through database interactions. In SpringBlog, the paper's case study says private post content can be reached through a public-data-driven path that fails to preserve the public-status restriction in an exception-handling path. A DBridge report like this tells a reviewer where private database-backed data may be exposed and which controller paths need authorization and query-condition review.

What was reproduced: the static DBridge HBAC output for SpringBlog and the artifact's `3 identified / 2 author-verified` summary row.

What was not reproduced: deployment of SpringBlog, HTTP exploit replay, or independent verification of the two author-validated vulnerabilities.

## Limitations

The run uses the artifact's preconfigured SpringBlog input and leakage model. Static taint paths are candidate evidence. A human should verify whether each controller path is reachable by an unauthorized user, whether the value is truly private, whether query predicates enforce ownership/public status, and whether the model attribute is rendered in an accessible response.

## Evidence

- Exit status: `.agent-artifacts/evidence/m2/springblog-hbac/exit-status.txt`
- Input snapshot: `.agent-artifacts/evidence/m2/springblog-hbac/input/rq4/`
- Output snapshot: `.agent-artifacts/evidence/m2/springblog-hbac/output/rq4-hbac/`
- Key output copy: `.agent-artifacts/evidence/m2/springblog-hbac/SpringBlog-row-leakage-pta-expected.txt`
