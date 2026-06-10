# DBridge Paper Summary

Paper: "Pointer Analysis for Database-Backed Applications", PLDI 2025, DOI `10.1145/3729307`.

## Problem And Goal

DBridge targets Java database-backed applications whose data flows cross application code, database frameworks, SQL, and the database. The paper argues that existing static analyses cannot capture these full Java-to-database value flows, especially when modern frameworks such as JDBC, Hibernate/JPA, and Spring Data JPA are involved (Section 1, pp. 204:1-204:3).

The goal is not only SQL string recovery. DBridge tries to statically build value flows that begin in Java request/application values, pass through framework APIs and generated SQL, enter abstract database rows/columns, and later return to Java objects and response-like sinks (Sections 1 and 4, pp. 204:2-204:9).

## Method

DBridge is a pointer analysis built on Tai-e. Its architecture has three cooperating parts (Section 4, pp. 204:7-204:9):

- Application analyzer: runs pointer analysis over Java app code, constructs call graph and points-to relations, and models Spring web features such as entry points and dependency injection.
- Database framework analyzer: models JDBC, JPA/Hibernate, and Spring Data JPA APIs by translating framework calls into framework primitives. It extracts object-table mappings, entity relationships, and persistence states.
- Database analyzer: converts J-SQL statements into SQL primitives, models abstract tables/rows/columns, and propagates points-to information through SQL execution.

The paper describes 19 framework primitives for database access behavior and SQL primitives for operations such as create, insert, select, update, where, join, expressions, predicates, and aliases (Sections 4-5, pp. 204:8-204:14). A key design choice is that database state is represented inside pointer analysis: tables, rows, and columns are modeled as objects/fields so values can flow through SQL and back into Java heap objects.

## Threat Model And Vulnerability Classes

The paper evaluates two security clients on top of DBridge's value-flow results (Section 6.4, pp. 204:19-204:20):

- Stored XSS: attacker-controlled input is stored in a database and later reaches a web output/rendering sink. The motivating example in Section 2 shows a user-supplied value persisted through JPA and later retrieved for page rendering, creating a stored-XSS pattern if the value contains script (Section 2.1, pp. 204:3-204:5).
- Horizontal broken access control (HBAC): high-confidentiality/private data flows through database operations to a low-confidentiality/public sink. The SpringBlog case study describes private post content returned through an alternate query path that omits the public-status restriction (Section 6.4.2, p. 204:20).

The paper's practical security claim is static discovery plus author/manual validation. Static output is a candidate vulnerability path; confirming a real vulnerability still requires validating reachability, web behavior, sink semantics, and exploitability.

## Evaluation Setup

The evaluation asks five research questions (Section 6, p. 204:16):

- RQ1: DBridge on DB-Micro, an 824-test benchmark suite covering SQL, JDBC, JPA, and Spring Data JPA interactions.
- RQ2: DBridge's recall, precision, and efficiency for Java-to-database value flows on 10 real-world Java web applications.
- RQ3: SQL statement identification compared with SLocator.
- RQ4: Stored XSS and HBAC security clients on real-world apps.
- RQ5: database schema-change impact analysis.

DB-Micro has 824 cases and ground-truth JSON for runtime Java-to-database value flows. DBridge passed 721/824 cases: 83/97 SQL, 18/18 JDBC, 270/324 JPA, and 350/385 Spring Data JPA (Section 6.1 and Fig. 5, pp. 204:16-204:17; artifact README Appendix A).

For real-world value-flow evaluation, the authors selected 10 Java web apps from GitHub, covering blogs, e-commerce, CMS, and other domains. They expanded tests to collect dynamic flows between meaningful request parameters and response variables, then compared static flows against those dynamic flows for recall and precision (Section 6.2, pp. 204:16-204:18). The paper reports average recall of 90% and precision of 75%.

For RQ4 security, the paper reports 136 identified Stored XSS paths with 34 real vulnerabilities verified by the paper authors, and 8 HBAC paths with 3 author-verified vulnerabilities. Table 3 reports JavaQuarkBBS at 19 Stored XSS paths identified and 19 verified by the paper authors; this is the M1 reproduced example (Section 6.4, Table 3, pp. 204:19-204:20).

## Key Results Relevant To Vulnerability Finding

DBridge's main vulnerability-finding value is that it can connect source-to-sink paths through database persistence and retrieval. Stored XSS and HBAC are both second-order patterns: the dangerous flow is not just within one request handler, but through the database and later request/response behavior (Sections 2.1 and 6.4, pp. 204:3-204:5 and 204:19-204:20).

The JavaQuarkBBS RQ4 result is a concrete paper-linked example. The paper reports 19 identified Stored XSS paths for JavaQuarkBBS, with 19 verified by the paper authors. The artifact command `./dbridge rq4 --run xss --app JavaQuarkBBS` reproduced an output file headed `Detected 19 taint path(s):`, matching the static path count in the paper/artifact summary. This reproduces the static-analysis result count, not the authors' separate browser/exploit validation.

## Limitations

The paper states DBridge is sound only with respect to the primitives it handles, not for the entire space of Java-to-database interactions (Section 5.3, p. 204:13). Main limitations include:

- SQL built-in functions and complex SQL expressions can be difficult to model.
- Criteria Query in JPA and Spring Data JPA is not fully handled because a single criterion can require many API calls and conditional query construction.
- Dynamically generated SQL through string concatenation is not handled well.
- Some real-world recall losses come from string-concatenated SQL and query conditions derived from complex calculations such as SQL functions or file parsing (Section 6.2.2, pp. 204:17-204:18).
- Some precision losses come from context-insensitive treatment of library code and conservative handling of complex framework features, including Criteria Query (Section 6.2.2, p. 204:18).
- For Stored XSS, the paper notes false positives due to imprecise sink selection and lack of front-end page analysis. Only sinks related to rich text rendering are likely to cause actual browser execution (Section 6.4.1, p. 204:19).

## Reproduction Notes

The artifact packages DBridge as Docker image `dbridge:v1`. The M1 run reused the loaded image and existing `dbridge-m0` container, ran the RQ4 JavaQuarkBBS XSS JUnit-backed command, and saved raw logs under `.agent-artifacts/evidence/m1/`.
