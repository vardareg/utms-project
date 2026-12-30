# Undergraduate Transfer Management System

UTMS follows an undergraduate transfer application at İzmir Institute of Technology (IZTECH) from the student's first submission through document checks, committee review and final approval.

`Java` `Spring Boot` `Spring Security` `React` `Vite` `H2`

![UTMS transfer form with a sample student applying to Computer Engineering, a GPA of 3.62 and a placeholder ID](docs/images/transfer.png)

*The local demo uses a seeded student and fictional application details.*

## How an application moves through UTMS

1. **Student** submits academic details and supporting documents. A returned application can be corrected and resubmitted.
2. **Student Affairs (OIDB)** checks the submission. Forwarding a valid application moves it directly to `UNDER_REVIEW` for the target department.
3. **Transfer committee (YGK)** records eligibility decisions and finalizes the department's evaluations. Eligible applications move to `FINALIZED`. Ineligible applications move to `REJECTED`.
4. **Student Affairs** can approve a finalized application or send a ranking back for revision. The Dean's Office has faculty-level oversight. Administrators manage accounts.

The [application service](utms-backend/src/main/java/com/iztech/utms/service/ApplicationService.java) controls status changes. The [evaluation service](utms-backend/src/main/java/com/iztech/utms/service/EvaluationService.java) separates draft decisions from finalization and records the acting user in the audit log.

## Quick start

Use JDK 21, Maven 3.9, Node.js 22.12 or later and npm. This development setup uses a temporary H2 database. Use sample data only.

**Start the API** in one terminal. The initialization flag lets Hibernate create the tables before Spring loads the sample rows.

```sh
git clone https://github.com/vardareg/utms-project.git
cd utms-project/utms-backend
mvn spring-boot:run \
  -Dspring-boot.run.arguments="--spring.jpa.defer-datasource-initialization=true --server.address=127.0.0.1"
```

**Start the web app** in another terminal from the repository root.

```sh
cd utms-frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open [UTMS](http://127.0.0.1:5173) and sign in with the sample `student` account in the [development seed data](utms-backend/src/main/resources/data.sql). The web client expects the API at `http://localhost:8080/api`. Open the transfer form and select a target department to explore the application shown above.

## Development

Run `npm run build` from `utms-frontend` to generate the production bundle.

Run `mvn -Dtest=WorkflowTest test` from `utms-backend` to exercise the [workflow integration test](utms-backend/src/test/java/com/iztech/utms/WorkflowTest.java). The current fixture needs updates to database initialization, required user fields and the review state. A successful web build does not validate this test.

- [User manual](docs/01-user-guides/user-manual.md) · [Distribution](docs/01-user-guides/distribution.md) · [Release notes](docs/01-user-guides/release-notes/)
- [Developer guide](docs/02-developer-guides/quick-start.md) · [Docker setup](docs/02-developer-guides/docker-setup.md) · [Git workflow](docs/02-developer-guides/git-guide.md)
- [Requirements](docs/03-project-specs/srs.md) · [System design](docs/03-project-specs/sdd.md) · [Project management](docs/03-project-specs/spmp.md)

## Credits

An **IZTECH Team 3** project. Egehan Vardar's contributions include [URL-based navigation](https://github.com/vardareg/utms-project/commit/8a898048b17020c4a92619335b229f8308468c46) and [a fix for blank dashboards](https://github.com/vardareg/utms-project/commit/c6013733fba83de9d26f18d3f59bd732a24f65c4).

© 2026 IZTECH Team 3
