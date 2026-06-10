# External Open Source Example: Callicoder Easy Notes

## Setup

This run uses `callicoder/spring-boot-mysql-rest-api-tutorial`, a real open source Spring Boot REST API that was not one of the applications named in the DBridge paper writeups in this workspace.

The checked-out revision was:

```text
842e64455ce9bc2dee07299c4acaf748e165de9c
```

The app is a compact Spring Boot 2.5.5, Spring Web, Spring Data JPA application. Its main persistence path is:

- `POST /api/notes` accepts a JSON `Note` request body and calls `noteRepository.save(note)`.
- `GET /api/notes` calls `noteRepository.findAll()`.
- `GET /api/notes/{id}` calls `noteRepository.findById(noteId)`.
- `PUT /api/notes/{id}` loads an existing `Note`, copies `title` and `content` from the request body, and calls `save`.

Evidence:

- External checkout: `.agent-artifacts/external-callicoder/app`
- Repository commit: `.agent-artifacts/evidence/external-callicoder/repo-commit.txt`
- Build log: `.agent-artifacts/evidence/external-callicoder/adapted/build.log`
- DBridge PTA transcript: `.agent-artifacts/evidence/external-callicoder/adapted/pta-mapped-run-transcript.log`
- DBridge XSS transcript: `.agent-artifacts/evidence/external-callicoder/adapted/xss-run-transcript.log`
- DBridge output snapshot: `.agent-artifacts/evidence/external-callicoder/adapted/dbridge-output/`

## Compatibility Adaptations

The original app built successfully with:

```bash
mvn -DskipTests package
```

DBridge needed three analysis-environment adaptations:

1. Removed `HikariCP-4.0.3.jar` from the processed fat jar. Soot failed on Hikari's optional Dropwizard metrics integration before reaching the application code.
2. Removed Spring Data auditing annotations from `Note` in the ignored external checkout. DBridge's `process-fatjar.sh` removes Spring jars and replaces them with DBridge mocks, so Hibernate reflection could not load `AuditingEntityListener`.
3. Added this repository mapping inside the container's DBridge resources:

```text
com.example.easynotes.repository.NoteRepository com.example.easynotes.model.Note
```

The adaptation diff for the external checkout is recorded in:

```text
.agent-artifacts/evidence/external-callicoder/adapted/analysis-adaptation.diff
```

These changes were not made to this repository's tracked source. They are compatibility shims for running the DBridge artifact on an application outside its bundled evaluation set.

## Command Or Interaction

Processed jar:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./process-fatjar.sh /pldi25/external/easy-notes/target/easy-notes-adapted-1.0.0.jar /pldi25/external/easy-notes/target/easy-notes-adapted-processed.jar'
docker exec dbridge-m0 bash -lc 'cp /pldi25/external/easy-notes/target/easy-notes-adapted-processed.jar /pldi25/external/easy-notes/target/easy-notes-adapted-processed-nohikari.jar && zip -q -d /pldi25/external/easy-notes/target/easy-notes-adapted-processed-nohikari.jar "BOOT-INF/lib/HikariCP-4.0.3.jar"'
```

Pointer/database run:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge reuse --run pta --output-dir /pldi25/external-output/easy-notes-adapted-mapped/ --fatjar-path /pldi25/external/easy-notes/target/easy-notes-adapted-processed-nohikari.jar --only-app true --app-package-prefix com.example.easynotes --app-entity-package-prefixes com.example.easynotes.model --output-filename easy-notes-pta --options "cs:5-call;advanced:db;"'
```

XSS-mode check with the artifact's RQ4 XSS config:

```bash
docker exec dbridge-m0 bash -lc 'cd /pldi25 && ./dbridge reuse --run xss --output-dir /pldi25/external-output/easy-notes-adapted-xss/ --fatjar-path /pldi25/external/easy-notes/target/easy-notes-adapted-processed-nohikari.jar --only-app true --app-package-prefix com.example.easynotes --app-entity-package-prefixes com.example.easynotes.model --output-filename easy-notes-xss --options "cs:5-call;advanced:db;taint-config:/pldi25/dbridge-source/src/test/resources/dbridge/config/rq4/xss-taint-config.yml;"'
```

Both successful DBridge runs ended with `BUILD SUCCESSFUL`.

## Observed Result

DBridge recognized the external app's web entry points:

```text
GET / -> <com.example.easynotes.controller.IndexController: java.lang.String sayHello()>
GET /api/notes/{id} -> <com.example.easynotes.controller.NoteController: com.example.easynotes.model.Note getNoteById(java.lang.Long)>
POST /api/notes -> <com.example.easynotes.controller.NoteController: com.example.easynotes.model.Note createNote(com.example.easynotes.model.Note)>
PUT /api/notes/{id} -> <com.example.easynotes.controller.NoteController: com.example.easynotes.model.Note updateNote(java.lang.Long,com.example.easynotes.model.Note)>
GET /api/notes -> <com.example.easynotes.controller.NoteController: java.util.List getAllNotes()>
DELETE /api/notes/{id} -> <com.example.easynotes.controller.NoteController: org.springframework.http.ResponseEntity deleteNote(java.lang.Long)>
```

It also injected the Spring Data repository bean:

```text
Did inject obj '[]:SpringBeanObj{alloc=noteRepository,type=com.example.easynotes.repository.NoteRepository}' into the field '<com.example.easynotes.controller.NoteController: com.example.easynotes.repository.NoteRepository noteRepository>' of 'SpringBeanObj{alloc=noteController,type=com.example.easynotes.controller.NoteController}'
```

The database-aware run generated SQL for the repository operations:

```text
SQL: INSERT INTO NOTES (CONTENT, CREATEDAT, TITLE, UPDATEDAT, ID) VALUES (SLOT0, SLOT1, SLOT2, SLOT3, SLOT4)
SQL: SELECT NOTE0_.ID AS ID1_0_, NOTE0_.CONTENT AS CONTENT2_0_, NOTE0_.CREATEDAT AS CREATEDA3_0_, NOTE0_.TITLE AS TITLE4_0_, NOTE0_.UPDATEDAT AS UPDATEDA5_0_ FROM NOTES NOTE0_
SQL: SELECT NOTE0_.ID AS ID1_0_0_, NOTE0_.CONTENT AS CONTENT2_0_0_, NOTE0_.CREATEDAT AS CREATEDA3_0_0_, NOTE0_.TITLE AS TITLE4_0_0_, NOTE0_.UPDATEDAT AS UPDATEDA5_0_0_ FROM NOTES NOTE0_ WHERE NOTE0_.ID=SLOT0
SQL: UPDATE NOTES SET CONTENT=SLOT0, TITLE=SLOT1, UPDATEDAT=SLOT2 WHERE ID=SLOT3
```

The XSS-mode run completed and produced points-to output, but no XSS sink finding for this REST API. That is expected for the artifact's default RQ4 XSS sink model, which targets Spring MVC model sinks such as `Model.addAttribute` and `ModelMap.put`, not JSON response serialization.

## Vulnerability Interpretation

This run is useful as an external-stack smoke test, not as a confirmed vulnerability.

DBridge successfully modeled the important database-backed behavior in an unbundled Spring Boot + Spring Data JPA app: request-body `Note` objects can be inserted, notes can be retrieved by id or in bulk, and existing rows can be updated with request-provided `title` and `content`.

For stored XSS review, the app shape is relevant because attacker-controlled note content is persisted and later returned by REST endpoints. Whether that is exploitable depends on a separate frontend or client that renders `title` or `content` as HTML. The default DBridge XSS configuration did not model JSON serialization or browser-side rendering, so this run does not claim a vulnerability.

## Limitations

This was not a fully untouched third-party run. The original repository built cleanly, but DBridge required compatibility shims for Hikari optional metrics bytecode, Spring Data auditing annotations after Spring jars were stripped, and a manual repository-to-entity mapping.

The result should be read as: DBridge can be applied to a similar unbundled Spring Boot/JPA stack with small artifact-specific setup, and it can recover meaningful endpoint and SQL evidence. It should not be read as a confirmed security finding in Easy Notes.

