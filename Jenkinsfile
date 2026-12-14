// LibraryHub CI/CD pipeline (Assignment 3: Assignment 2's pipeline extended with a Selenium test stage).
//
// Trigger : GitHub webhook http://<EC2-IP>:8080/github-webhook/ on every push to this repository
// Stages  : Checkout -> Build in Docker -> Deploy with Docker Compose -> Smoke test
//           -> Checkout tests (separate GitHub repository) -> Selenium tests in Docker
//           -> publish JUnit results -> e-mail the results to the author of the pushed commit
// Needs   : plugins Git, Pipeline, Docker Pipeline, GitHub, JUnit, Email Extension, Credentials Binding;
//           Secret file credential "libraryhub-ci-env" (same keys as .env.example);
//           the jenkins user in the docker group.

pipeline {
    agent any

    triggers {
        githubPush()
    }

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timeout(time: 25, unit: 'MINUTES')
    }

    environment {
        REPO_URL        = 'https://github.com/amnaahmadh/libraryhub-devops.git'
        TESTS_REPO_URL  = 'https://github.com/amnaahmadh/libraryhub-selenium-tests.git'
        BRANCH          = 'main'
        BUILD_IMAGE     = 'node:22-alpine'
        TEST_IMAGE      = 'markhobson/maven-chrome:jdk-21'     // JDK 21 + Maven + Chrome + ChromeDriver
        CI_COMPOSE_FILE = 'docker-compose.jenkins.yml'
        APP_PORT        = '8081'
        APP_NETWORK     = 'libraryhub-ci_default'              // network created by docker-compose.jenkins.yml
        TEST_BASE_URL   = 'http://web:3000'                    // the web service, seen from inside that network
        TESTS_DIR       = 'selenium-tests'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: env.BRANCH, url: env.REPO_URL
                script {
                    env.GIT_COMMIT_SHORT = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    env.COMMIT_AUTHOR    = sh(script: 'git log -1 --format=%an', returnStdout: true).trim()
                    env.COMMIT_EMAIL     = sh(script: 'git log -1 --format=%ae', returnStdout: true).trim()
                    env.COMMITTER_EMAIL  = sh(script: 'git log -1 --format=%ce', returnStdout: true).trim()
                    env.COMMIT_MESSAGE   = sh(script: 'git log -1 --format=%s', returnStdout: true).trim()
                }
                echo "Commit ${env.GIT_COMMIT_SHORT} by ${env.COMMIT_AUTHOR} <${env.COMMIT_EMAIL}>: ${env.COMMIT_MESSAGE}"
            }
        }

        stage('Build in Docker') {
            steps {
                script {
                    // Throw-away Node.js container with the workspace mounted; node_modules is written
                    // to the workspace and later mounted into the application container.
                    docker.image(env.BUILD_IMAGE).inside('-e npm_config_cache=/tmp/.npm') {
                        dir('app') {
                            sh 'node --version && npm --version'
                            sh 'npm ci --omit=dev --no-audit --no-fund'
                            sh 'find . -name "*.js" -not -path "./node_modules/*" | xargs -n 1 node --check'
                        }
                    }
                }
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                withCredentials([file(credentialsId: 'libraryhub-ci-env', variable: 'APP_ENV_FILE')]) {
                    sh '''
                        export APP_UID="$(id -u)" APP_GID="$(id -g)"
                        compose() { docker compose -f "$CI_COMPOSE_FILE" --env-file "$APP_ENV_FILE" "$@"; }
                        compose config --quiet
                        compose up -d --wait --wait-timeout 150 db
                        compose up -d --wait --wait-timeout 120 --no-deps --force-recreate web \
                            || { compose logs --tail=80; exit 1; }
                        compose ps
                    '''
                }
                script {
                    def ip = sh(script: 'curl -fsS -m 5 https://checkip.amazonaws.com || true', returnStdout: true).trim()
                    env.APP_URL = "http://${ip ?: 'localhost'}:${env.APP_PORT}/"
                }
            }
        }

        stage('Smoke test') {
            steps {
                sh '''
                    curl -fsS --retry 10 --retry-delay 3 --retry-all-errors "http://localhost:$APP_PORT/health" | tee health.json
                    echo
                    grep -q "$GIT_COMMIT_SHORT" health.json
                    curl -fsS "http://localhost:$APP_PORT/books" | grep -q "LibraryHub"
                '''
                echo "LibraryHub build #${env.BUILD_NUMBER} (${env.GIT_COMMIT_SHORT}) is live at ${env.APP_URL}"
            }
        }

        stage('Checkout tests') {
            steps {
                dir(env.TESTS_DIR) {
                    git branch: env.BRANCH, url: env.TESTS_REPO_URL
                    script {
                        env.TESTS_COMMIT = sh(script: 'git log -1 --format="%h %s"', returnStdout: true).trim()
                    }
                }
                echo "Selenium tests at ${env.TESTS_COMMIT}"
            }
        }

        stage('Selenium tests in Docker') {
            steps {
                script {
                    // Headless Chrome runs in a throw-away container attached to the application's
                    // Docker network, so it reaches the freshly deployed web container by service name.
                    // Failed tests do not stop Maven; the junit step below marks the build UNSTABLE.
                    // --entrypoint='' skips the image's mvn-entrypoint.sh, so Jenkins' keep-alive command
                    // runs directly (otherwise Jenkins logs a misleading ENTRYPOINT error).
                    docker.image(env.TEST_IMAGE).inside("--network ${env.APP_NETWORK} --shm-size=1g --entrypoint=''") {
                        dir(env.TESTS_DIR) {
                            sh '''
                                export HOME="$WORKSPACE_TMP/home" && mkdir -p "$HOME"
                                google-chrome --version && chromedriver --version
                                mvn -B -ntp -Dmaven.repo.local="$WORKSPACE/.m2/repository" \
                                    -DBASE_URL="$TEST_BASE_URL" -Dmaven.test.failure.ignore=true clean test
                            '''
                        }
                    }
                }
            }
            post {
                always {
                    script {
                        def results = junit(testResults: "${env.TESTS_DIR}/target/surefire-reports/TEST-*.xml", allowEmptyResults: true)
                        env.TEST_TOTAL   = "${results.totalCount}"
                        env.TEST_PASSED  = "${results.passCount}"
                        env.TEST_FAILED  = "${results.failCount}"
                        env.TEST_SKIPPED = "${results.skipCount}"
                        echo "Selenium: ${results.totalCount} tests, ${results.passCount} passed, ${results.failCount} failed, ${results.skipCount} skipped"
                    }
                    archiveArtifacts artifacts: "${env.TESTS_DIR}/target/test-summary.html, ${env.TESTS_DIR}/target/screenshots/*.png, ${env.TESTS_DIR}/target/surefire-reports/*",
                                     allowEmptyArchive: true, fingerprint: false
                }
            }
        }
    }

    post {
        always {
            script {
                def recipient = commitEmailAddress()
                def summaryFile = "${env.TESTS_DIR}/target/test-summary.html"
                def testTable = fileExists(summaryFile) ? readFile(summaryFile)
                        : '<p><b>The Selenium test stage did not run</b>: an earlier stage failed (see the log below).</p>'

                if (recipient) {
                    echo "E-mailing the test results to the commit author: ${recipient}"
                } else {
                    echo 'WARNING: the commit carries no deliverable e-mail address; only a manual requester is notified.'
                }
                emailext(
                    to: recipient ?: '',
                    recipientProviders: [requestor()],
                    subject: "LibraryHub CI #${env.BUILD_NUMBER}: ${currentBuild.currentResult}" +
                             (env.TEST_TOTAL ? " - Selenium ${env.TEST_PASSED}/${env.TEST_TOTAL} passed" : '') +
                             " (${env.GIT_COMMIT_SHORT ?: 'no commit'})",
                    mimeType: 'text/html',
                    body: emailBody(testTable),
                    attachmentsPattern: "${env.TESTS_DIR}/target/test-summary.html, ${env.TESTS_DIR}/target/screenshots/*.png"
                )
            }
        }
    }
}

// ---------------------------------------------------------------------------------------------
// Recipient: the person who made the pushed commit, taken from the commit itself (never hard-coded).
//   1. the commit's author e-mail (git log -1 --format=%ae)
//   2. the committer e-mail, if the author e-mail is a GitHub no-reply address
//   3. for <id>+<login>@users.noreply.github.com: the public e-mail of <login> on GitHub
// ---------------------------------------------------------------------------------------------
def commitEmailAddress() {
    def author = (env.COMMIT_EMAIL ?: '').trim()
    if (isDeliverable(author)) return author

    def committer = (env.COMMITTER_EMAIL ?: '').trim()
    if (isDeliverable(committer)) return committer

    def login = noreplyLogin(author)
    if (login) {
        def publicEmail = sh(returnStdout: true, script: """
            curl -fsS -m 10 -H 'Accept: application/vnd.github+json' 'https://api.github.com/users/${login}' \
              | sed -n 's/^ *"email": *"\\([^"]*\\)".*/\\1/p' || true
        """).trim()
        if (isDeliverable(publicEmail)) return publicEmail
        echo "GitHub user ${login} has no public e-mail address."
    }
    return null
}

@NonCPS
def isDeliverable(String address) {
    return address && address.contains('@') &&
           !address.toLowerCase().endsWith('@users.noreply.github.com') &&
           address.toLowerCase() != 'noreply@github.com'
}

// "12345+octocat@users.noreply.github.com" or "octocat@users.noreply.github.com" -> "octocat"
@NonCPS
def noreplyLogin(String address) {
    def a = (address ?: '').toLowerCase()
    if (!a.endsWith('@users.noreply.github.com')) return null
    def local = a.substring(0, a.indexOf('@'))
    def login = local.substring(local.indexOf('+') + 1)
    return login ==~ /[a-z0-9-]+/ ? login : null
}

@NonCPS
def html(value) {
    return (value ?: '-').toString().replace('&', '&amp;').replace('<', '&lt;').replace('>', '&gt;')
}

@NonCPS
def emailBody(String testTable) {
    def result = currentBuild.currentResult
    def colour = result == 'SUCCESS' ? '#15803d' : (result == 'UNSTABLE' ? '#a16207' : '#b91c1c')
    def cause = '-'
    try {
        cause = currentBuild.getBuildCauses()[0].shortDescription
    } catch (err) { }

    def rows = [
        'Job'          : "${env.JOB_NAME} #${env.BUILD_NUMBER}",
        'Result'       : result,
        'Triggered by' : cause,
        'Commit'       : "${env.GIT_COMMIT_SHORT ?: '-'}: ${env.COMMIT_MESSAGE ?: '-'}",
        'Author'       : "${env.COMMIT_AUTHOR ?: '-'} <${env.COMMIT_EMAIL ?: '-'}>",
        'Test code'    : env.TESTS_COMMIT ?: '-',
        'Selenium'     : env.TEST_TOTAL ? "${env.TEST_TOTAL} tests: ${env.TEST_PASSED} passed, ${env.TEST_FAILED} failed, ${env.TEST_SKIPPED} skipped" : 'not run',
        'Duration'     : currentBuild.durationString.replace(' and counting', ''),
    ].collect { label, value -> "<tr><td><b>${label}</b></td><td>${html(value)}</td></tr>" }.join('\n')

    def app = env.APP_URL ? "<a href=\"${env.APP_URL}\">${env.APP_URL}</a>" : 'not deployed'
    def log = result == 'SUCCESS' ? '' : """<p><b>Last lines of the build log</b></p>
<pre style="background:#f5f7fb;border:1px solid #dfe4ee;padding:8px;font-size:12px">\${BUILD_LOG, maxLines=40, escapeHtml=true}</pre>"""

    return """<html><body style="font-family:Segoe UI,Arial,sans-serif;font-size:14px;color:#1c2333">
<h2 style="color:${colour};margin:0 0 10px">LibraryHub build #${env.BUILD_NUMBER}: ${result}</h2>
<table cellpadding="6" style="border-collapse:collapse">
${rows}
<tr><td><b>Application</b></td><td>${app}</td></tr>
<tr><td><b>Test report</b></td><td><a href="${env.BUILD_URL}testReport/">${env.BUILD_URL}testReport/</a></td></tr>
<tr><td><b>Console output</b></td><td><a href="${env.BUILD_URL}console">${env.BUILD_URL}console</a></td></tr>
</table>
<p>Pipeline: Checkout &rarr; Build in Docker &rarr; Deploy with Docker Compose &rarr; Smoke test &rarr;
Checkout tests &rarr; Selenium tests in Docker (headless Chrome)</p>
<hr style="border:0;border-top:1px solid #dfe4ee">
${testTable}
${log}
</body></html>"""
}
