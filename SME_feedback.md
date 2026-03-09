# SME Feedback: Configuration Management and Version Control
**Module:** Week 2, Class 3 — Configuration Management and Version Control  
**Reviewer:** Sumit Rahman  
**Documents Reviewed:** README.md (student-facing), Instructor Guide  

---

## Overall Assessment

This is a well-motivated module. The "snowflake server" analogy, the Git rollback example, and the Docker Compose multi-service demo are all strong instructional anchors. The theory coverage is solid for all three learning objectives. The main issues are structural — the same 60-min lecture / 60-min lab split problem from Lessons 1 and 2 persists, the lab section defers entirely to an external guide that does not exist yet, and several practical prerequisites are absent from student-facing content.

---

## 1. Alignment with Syllabus and Competency Map

| Learning Objective (Competency Map) | Covered in README? | Covered in Instructor Guide? | Notes |
|---|---|---|---|
| Define the purpose of configuration management in AI operations | ✅ Yes | ✅ Yes | Dependency clash example is concrete and effective |
| Apply version control to track and manage changes to system configurations | ✅ Yes | ✅ Yes | The Mermaid `gitGraph` diagram is the strongest visual in the module |
| Assess how automation tools improve reliability and reduce operational risk | ✅ Yes | ✅ Yes | Docker Compose YAML snippet in the instructor guide is appropriate |

**Verdict:** All three LOs are addressed. Coverage is proportionate and well-ordered.

---

## 2. README vs. Instructor Guide Consistency

**Issue 2.1 — Docker Compose YAML Example Appears Only in the Instructor Guide**  
The instructor guide contains a concrete `docker-compose.yml` snippet showing `model_api` and `redis_cache` services with port mappings and an environment variable. The student README (Section 3) describes Docker Compose conceptually but contains no code example. Students arriving at the lab with no prior Docker Compose exposure will have seen no syntax at all. The YAML snippet from the instructor guide (or a version of it) should be in the student README.

**Issue 2.2 — Pacing Table Gives Lab Only 25 Minutes**  
The README session breakdown allocates 25 minutes to the lab and 95 minutes to instruction. The Pacing Guide specifies 60 minutes of lab time per class session. This is now the third consecutive module with this structural mismatch. **Recommendation:** The session breakdown table in all three Lesson 1 READMEs should be updated to reflect 60-min instruction / 60-min lab. The 120-minute unified block framing should be retired.

---

## 3. Technical Content — Accuracy and Completeness

**Issue 3.1 — Docker Compose `version` Field Is Deprecated**  
The instructor guide YAML snippet begins with `version: '3.8'`. As of Docker Compose v2 (current), the `version` field at the top of `docker-compose.yml` is deprecated and ignored. Including it teaches students a pattern they will immediately see flagged as a warning in their terminals. The starter files produced for this lab omit this field, and the recommendation is to remove it from the instructor guide snippet as well.

**Issue 3.2 — No `Dockerfile` Reference**  
The module discusses Docker containers but never shows or references a `Dockerfile`. Students are expected to run `docker-compose up` in the lab using images — but the conceptual gap between "a Docker image" and "a Dockerfile that builds it" is left unaddressed. For students who have not used Docker before, this will cause confusion when they encounter `build: .` directives in real-world compose files. A one-paragraph explanation of the Dockerfile → image → container build chain should be added to Section 3 or the lab README.

**Issue 3.3 — `docker-compose` vs `docker compose` CLI Distinction Not Mentioned**  
Docker Compose V1 used the `docker-compose` command (hyphen). Docker Compose V2 (installed with Docker Desktop) uses `docker compose` (space, as a Docker CLI plugin). Both exist in the wild and students will encounter both in tutorials. The lab README should note which version is expected and which command to use.

---

## 4. Theory-to-Lab Alignment Recommendations

> *The following are recommendations for alignment — not criticisms. The lesson was written before the lab materials existed.*

**Recommendation 4.1 — Add Docker Compose Syntax to the Lecture**  
The lab asks students to write and extend a `docker-compose.yml`. Section 3 of the README introduces the concept but provides no syntax. Adding the `docker-compose.yml` snippet from the instructor guide (expanded slightly to include a `healthcheck` block) to the student README would directly scaffold the core lab tasks.

**Recommendation 4.2 — Add Environment Variable Injection Pattern**  
The lab uses `.env` files to manage environment-specific configuration (dev vs. staging vs. production). The lecture mentions "declarative configuration" and the Twelve-Factor App resource references environment variables, but the `.env` file pattern is not shown. A short code block illustrating `env_file:` in a Compose service would close this gap.

**Recommendation 4.3 — Add `docker compose logs` and `docker compose ps` Commands**  
The lab asks students to inspect running containers and diagnose a simulated incident. The lecture teaches the concept of observability through version control rollbacks but does not show any Docker CLI inspection commands. At minimum, `docker compose ps`, `docker compose logs <service>`, and `docker compose down` should be shown in the lecture README so students have a reference when working through the lab.

**Recommendation 4.4 — Expand `gitGraph` Example to Include a Rollback Commit**  
The Mermaid `gitGraph` diagram in Section 2 is well-constructed. Adding one more commit on `main` labelled `"Revert: Roll back broken config"` (triggered by a hypothetical production incident) would directly mirror what students will do in the lab's stretch problem and reinforce the rollback narrative in the Practical Example below the diagram.

---

## 5. Prerequisites and Setup — Gaps

| Requirement | In README? | In Instructor Guide? | Risk |
|---|---|---|---|
| Install Docker Desktop | ❌ No | ✅ Mentioned (students should have it) | Medium — not all students will have installed it |
| Verify `docker compose version` | ❌ No | ❌ No | Medium — V1/V2 conflict causes confusing errors |
| Clone starter repo / receive files | ❌ No | ✅ Mentioned vaguely | High — lab cannot start without files |
| Docker Hub account (for pulling images) | ❌ No | ❌ No | Low — Docker Hub allows anonymous pulls with rate limits |

The lab README produced alongside this feedback addresses all four gaps.

---

## 6. Minor Issues

- **Section 1, `scikit-learn` example:** The module uses `scikit-learn` 1.0 vs. 1.2 as the version clash example. This is accurate — `fit_transform` return type changed between these versions. Good choice.
- **Resources (Section 6):** The Git Branching Strategies link points to Atlassian's GitFlow guide. For an operations/DevOps audience, trunk-based development is arguably more relevant than GitFlow. Consider adding a trunk-based development reference alongside the GitFlow link.
- **Instructor guide debrief Q1:** *"How many lines of code would you need to add to your Docker Compose file?"* — this question anchors on line count, which is a superficial metric. A stronger question: *"What three things does Compose handle automatically when you add a new service that you would have to do manually without it?"* (networking, environment isolation, dependency ordering via `depends_on`).

---

## Summary of Action Items

| Priority | Issue | Type | Owner |
|---|---|---|---|
| High | Restructure session breakdown to 60-min lecture / 60-min lab | Fix | Content Author |
| High | Add Docker Compose YAML example to student README | Fix | Content Author |
| High | Remove deprecated `version:` field from YAML example | Fix | Content Author |
| Medium | Add Dockerfile → image → container explanation to README | Fix | Content Author |
| Medium | Note `docker compose` vs `docker-compose` CLI distinction | Fix | Content Author |
| Medium | Add `docker compose ps / logs / down` commands to README | Recommendation | Content Author |
| Medium | Add `.env` file pattern to README | Recommendation | Content Author |
| Medium | Expand `gitGraph` to include a revert commit | Recommendation | Content Author |
| Low | Replace debrief Q1 with a stronger operational question | Recommendation | Content Author |
| Low | Add trunk-based development reference to Resources | Recommendation | Content Author |
