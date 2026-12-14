# LibraryHub: Docker, Jenkins CI/CD and Selenium tests on AWS EC2

DevOps for Cloud Computing (CSC418), Assignments 2 and 3. Amna Ahmad, SP23-BAI-004.

LibraryHub is a three-tier Library Management System (Node.js 22 + Express + EJS, MySQL 8.4) with
user management, a book catalogue, loans with fines, and an admin dashboard. This repository holds
the application code and everything needed to run it in containers on one EC2 instance.

The automated browser tests live in a separate repository:
**https://github.com/amnaahmadh/libraryhub-selenium-tests** (30 Selenium test cases, headless Chrome).

| Path | Purpose |
|---|---|
| `app/` | Application source code |
| `Jenkinsfile` | **CI/CD pipeline**: Checkout, Build in Docker, Deploy, Smoke test, Selenium tests in Docker, e-mail |
| `docker-compose.jenkins.yml` | Stack deployed by the pipeline: code attached as a volume, MySQL with a named volume |
| `Dockerfile`, `.dockerignore` | Assignment 2, Part I: builds the web server image `amminah/libraryhub:1.0` |
| `docker-compose.yml` | Assignment 2, Part I: runs the image from Docker Hub with MySQL |
| `mysql-init/` | Creates the read-only `evaluator` database user on first start |
| `scripts/ec2-setup.sh` | Installs Docker, Docker Compose, Java 21 and Jenkins on Ubuntu; pre-pulls the images |
| `scripts/deploy-part1.sh` | Starts Assignment 2, Part I on the EC2 instance |
| `.env.example` | Keys of the secrets file used by both compose files |

## Endpoints on the EC2 instance

| Service | Pipeline deployment (started by Jenkins) |
|---|---|
| Web application | `http://<EC2-IP>:8081/` (8081 -> 3000) |
| MySQL | `<EC2-IP>:3308` (3308 -> 3306) |
| Containers | `libraryhub-ci-web`, `libraryhub-ci-db` on network `libraryhub-ci_default` |
| Data volume | `libraryhub-ci_mysql-data` |
| Jenkins | `http://<EC2-IP>:8080/` |

Health check: `/health` (JSON, HTTP 200 when the database is connected). `/about` shows the
deployment, the Jenkins build number and commit, and the container that served the request.

Application accounts: `admin@library.com` / `Admin@123` and `member@library.com` / `Member@123`.

## CI/CD pipeline

A push to `main` triggers the GitHub webhook `http://<EC2-IP>:8080/github-webhook/`. Jenkins then:

1. **Checkout**: clones this repository and reads the commit's author name and e-mail.
2. **Build in Docker**: `npm ci` and a syntax check inside a throw-away `node:22-alpine` container.
3. **Deploy with Docker Compose**: brings up MySQL and the web server with `docker-compose.jenkins.yml`.
4. **Smoke test**: `/health` must report the database connected and the commit just built.
5. **Checkout tests**: clones the Selenium test repository into `selenium-tests/`.
6. **Selenium tests in Docker**: runs `mvn test` in `markhobson/maven-chrome:jdk-21` (JDK, Maven,
   Chrome, ChromeDriver) attached to the network `libraryhub-ci_default`; headless Chrome opens the
   application at `http://web:3000`. Results are published with the JUnit plugin; a failed test marks
   the build UNSTABLE.
7. **E-mail**: the results table, a link to the Jenkins test report and screenshots of any failed test
   are sent to the **author of the pushed commit**. The address is read from the commit
   (`git log -1 --format=%ae`); nothing is hard-coded. For GitHub no-reply addresses the committer
   address or the user's public GitHub e-mail is used instead.

The deployment is down until the first push. To take it down again:

```bash
docker compose -p libraryhub-ci down
```

## Assignment 2, Part I: build, push and run

```bash
docker build -t amminah/libraryhub:1.0 .
docker push amminah/libraryhub:1.0

# on the EC2 instance
bash scripts/ec2-setup.sh
DB_READONLY_PASSWORD=<password> bash scripts/deploy-part1.sh    # writes .env, then docker compose up -d
```

Database integration can be checked with the read-only account `evaluator` (SELECT on `library_db`
only), e.g. `mysql -h <EC2-IP> -P 3307 -u evaluator -p library_db`.
