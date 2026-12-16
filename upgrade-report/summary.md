# Java 21 Upgrade — Executive Report  
**Project:** spring-petclinic-microservices · **Branch:** main-upgrade-16Dec26-itr-2 · **Date:** 2026-12-16  
  
---  
  
## 1. Executive Summary  
  
- 🎯 This iteration upgraded the Spring PetClinic microservices application from **Java 17 to Java 21** using the OpenRewrite recipe `com.amazonaws.java.migrate.OfficialUpgradeToJava21WithoutIfElseIfToSwitch` (rewrite 6.42.0), followed by an Amazon Kiro CLI AI verification pass.  
- ✅ The upgrade is **complete and successful**: the post-upgrade verification build passed with zero compilation errors across all 8 service modules, and all 9 automated tests passed with 0 failures and 0 skipped.  
- 🔧 The scope of change was narrow: 4 source files were modified (pom.xml, Dockerfile, one production Java file, one test Java file) and one documentation file (summary.md) was added. No dependencies were added, removed, or upgraded.  
- 🛡️ The static runtime validation confirmed no Java-17-incompatible Spring artifacts are present. The application's runtime behaviour under Java 21 is **not verified** because the smoke-start tier was not enabled (see Risks).  
- ⚠️ Two deprecation-use warnings were emitted during compilation (`Pet.java` and `Visit.java`) — the build succeeded, but these flag use of a deprecated JDK API that may require attention in a future JDK release.  
  
---  
  
## 2. Application Changes  
  
- 📦 **5 files changed** on the branch: 47 insertions, 7 deletions (source: `report.json` / `git diff --stat`)  
  - `pom.xml` — Java version property bumped  
  - `docker/Dockerfile` — base images updated to Java 21  
  - `spring-petclinic-genai-service/src/main/java/…/AIDataProvider.java` — sequenced collection API modernisation  
  - `spring-petclinic-api-gateway/src/test/java/…/VisitsServiceClientIntegrationTest.java` — sequenced collection API modernisation (test)  
  - `summary.md` — upgrade verification document added by the Kiro CLI AI pass  
- 🔄 **Dependencies:** no dependencies added, removed, or upgraded  
- 🏗️ **Stack after upgrade:** Java 21 · Spring Boot 4.0.1 · Spring Cloud 2025.1.0  
  
---  
  
## 3. Tools Used  
  
- ☕ **Java SDK:** OpenJDK 64-Bit Server VM 21.0.13.1 (`javac [debug parameters release 21]`)  
- 🔁 **OpenRewrite:** version 6.42.0, recipe `com.amazonaws.java.migrate.OfficialUpgradeToJava21WithoutIfElseIfToSwitch` (transform engine: `OPENREWRITE_WITH_Q`)  
- 🤖 **Amazon Kiro CLI:** version 2.35.1, model **Claude Sonnet 4.6** (AI verification and build-fix pass)  
  
---  
  
## 4. Code Changes  
  
All changes are as shown by `git diff 305a1f1 HEAD`.  
  
### `pom.xml`  
- 🔢 `<java.version>17</java.version>` → `<java.version>21</java.version>`  
  - Applied by sub-recipe `org.openrewrite.maven.UpdateMavenProjectPropertyJavaVersion` via `org.openrewrite.java.migrate.UpgradeBuildToJava21`  
  
### `docker/Dockerfile`  
- 🐳 `FROM eclipse-temurin:17 AS builder` → `FROM eclipse-temurin:21 AS builder`  
- 🐳 `FROM eclipse-temurin:17` → `FROM eclipse-temurin:21` (runtime image)  
  - Applied by sub-recipe `org.openrewrite.docker.ChangeFrom` via `org.openrewrite.java.migrate.UpgradeDockerImageVersion`  
  
### `spring-petclinic-genai-service/src/main/java/…/AIDataProvider.java`  
- 🔗 `discoveryClient.getInstances("customers-service").get(0).getUri()` → `.getFirst().getUri()`  
  - Applied by sub-recipe `org.openrewrite.java.migrate.util.ListFirstAndLast` via `org.openrewrite.java.migrate.util.SequencedCollection`  
  - Adopts the Java 21 `SequencedCollection.getFirst()` API; semantically equivalent to `get(0)` on a non-empty list  
  
### `spring-petclinic-api-gateway/src/test/java/…/VisitsServiceClientIntegrationTest.java`  
- 🔗 Three occurrences of `visits.items().get(0)` → `visits.items().getFirst()` in helper method `assertVisitDescriptionEquals`  
  - Applied by the same `ListFirstAndLast` sub-recipe  
  
---  
  
## 5. Risks  
  
- ⚠️ **Application boot not verified:** The smoke-start tier was skipped (opt-in only). The upgrade is verified at compile time and unit-test level only. Runtime behaviour under Java 21 — including Spring context startup, service discovery, and AI/vector-store wiring in `genai-service` — has **not** been confirmed in this iteration.  
- ⚠️ **Deprecated API usage in `Pet.java` and `Visit.java`:** The post-upgrade compiler logged `uses or overrides a deprecated API` for both `spring-petclinic-customers-service/…/Pet.java` and `spring-petclinic-visits-service/…/Visit.java`. The build still passes, but these usages may become errors in a future JDK and should be investigated with `-Xlint:deprecation`.  
- ⚠️ **Mockito dynamic agent loading:** All test modules emit `Dynamic loading of agents will be disallowed by default in a future release`. This is non-breaking today but will cause test failures in a future JDK. Mockito should be configured as a `-javaagent` via the Surefire plugin argLine to avoid this.  
- ⚠️ **`getFirst()` throws on empty list:** The `List.getFirst()` calls in `AIDataProvider` (production code) and `VisitsServiceClientIntegrationTest` will throw `NoSuchElementException` on an empty list rather than `IndexOutOfBoundsException`. Callers that catch `IndexOutOfBoundsException` to handle the empty-list case will no longer catch the new exception type.  
- ℹ️ **Spring Framework version managed by BOM:** The static validator reports "effective Spring n/a: no build file pins a Spring Framework version; a Spring Boot parent or imported BOM, if present, manages it." Spring Boot 4.0.1 manages the Spring Framework version via its BOM; the validator's "OK (static)" result confirms no incompatible Spring artefacts were detected.  
- ℹ️ **Confidence score 88 / High** (source: `report.json`): code subscore is 70, reflecting the narrow scope of source changes rather than any defect.  
  
---  
  
## 6. Time Savings  
  
- ⏱️ **Transformation duration:** 6 minutes  
- 💡 **Estimated time saved vs. manual upgrade:** 20 minutes  
  
---  
  
## 7. Next Steps  
  
- 🚀 **Enable the smoke-start tier** (`export ENABLE_RUNTIME_VALIDATION=true`) in a follow-up iteration to verify that all 8 services start successfully under Java 21.  
- 🔍 **Investigate deprecated API usage** in `Pet.java` and `Visit.java` by recompiling with `-Xlint:deprecation` and applying the recommended replacements before a future JDK removes them.  
- 🧪 **Fix Mockito agent loading** — add `-javaagent:/path/to/mockito-core.jar` to the Surefire `argLine` (or use `${argLine}` with the agent configured in `jvmArgs`) to eliminate the dynamic-attach warning across all service modules.  
- 📋 **Review `getFirst()` empty-list handling** in `AIDataProvider.getCustomerServiceUri()` — confirm the caller handles `NoSuchElementException` (or add an explicit empty-check) in case the discovery client returns no instances.  
- 🔄 **Submit pull request** — `report.json` shows `pullrequest_submission: not_started`; the branch is ready for PR creation once the above items are assessed.

## Verification results

Copied from this iteration's report.json, progress.json and runtime-validation.log after the final build. This section is not written by the AI.

- 🛠️ Post-upgrade verification build: SUCCESS
- 🧪 Automated tests: 9 tests run
- ⏱️ Transformation duration: 6 minute(s)
- ⏳ Estimated time saved: 20 minute(s)
- 🚦 Runtime validation (runtime-validation.log):
  - OK (static): no Java-17-incompatible Spring detected (effective Spring n/a: no build file pins a Spring Framework version; a Spring Boot parent or imported BOM, if present, manages it).
  - Smoke-start tier skipped (opt-in: export ENABLE_RUNTIME_VALIDATION=true to enable an advisory app-boot check).

## Kiro credit usage

💳 Kiro CLI credits used: 4.69  
Includes 0.48 for job setup (startup smoke test and knowledge-base indexing).  

## Codebase index refresh

- Outcome: Refreshed
- Reason: No indexed commit is recorded for this module, so the index is refreshed.
- Source commit at transformation start: 305a1f13e4f961001d4e6cb50a9db51dc3fc5967
- Waited on an index run that was already in progress
- Duration: 348.1s
