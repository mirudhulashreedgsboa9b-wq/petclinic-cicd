pipeline {
    agent any
    environment {
        JAVA_HOME = 'C:\\Program Files\\Eclipse Adoptium\\jdk-25.0.5.10002-hotspot'
        npm_config_cache = 'D:\\npm-cache'
    }
    stages {
        stage('Backend: Build, Test, Coverage') {
            steps {
                dir('backend') {
                    git branch: 'master', url: 'https://github.com/spring-petclinic/spring-petclinic-rest.git'
                    bat 'mvnw.cmd clean verify'
                }
            }
        }
        stage('Frontend: Build, Test, Coverage') {
            steps {
                dir('frontend') {
                    git branch: 'master', url: 'https://github.com/spring-petclinic/spring-petclinic-angular.git'
                    bat 'npm ci'
                    bat 'npm run build'
                    bat 'npm run test:coverage'
                }
            }
        }
        stage('Gitleaks Scan') {
            steps {
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    bat 'D:\\tools\\gitleaks\\gitleaks.exe git backend --redact --report-format json --report-path gitleaks-backend.json'
                }
                catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
                    bat 'D:\\tools\\gitleaks\\gitleaks.exe git frontend --redact --report-format json --report-path gitleaks-frontend.json'
                }
            }
            post {
                always {
                    archiveArtifacts artifacts: 'gitleaks-*.json', allowEmptyArchive: true
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    dir('backend') {
                        bat 'mvnw.cmd org.sonarsource.scanner.maven:sonar-maven-plugin:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=petclinic-backend'
                    }
                    dir('frontend') {
                        bat 'npx --yes @sonar/scan -Dsonar.host.url=http://localhost:9000 -Dsonar.projectKey=petclinic-frontend -Dsonar.sources=src -Dsonar.tests=src -Dsonar.test.inclusions=**/*.spec.ts -Dsonar.exclusions=**/*.spec.ts -Dsonar.javascript.lcov.reportPaths=coverage/**/lcov.info'
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                withEnv(['JENKINS_NODE_COOKIE=dontKillMe']) {
                    powershell '''
                    $ErrorActionPreference = "Stop"
                    $d = "D:/deploy/petclinic"
                    Get-NetTCPConnection -LocalPort 9966,4200 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
                    Start-Sleep 5
                    if (Test-Path "$d/web") { Remove-Item "$d/web" -Recurse -Force }
                    New-Item -ItemType Directory -Force "$d/web" | Out-Null
                    Copy-Item backend/target/spring-petclinic-rest-*.jar "$d/app.jar" -Force
                    $src = "frontend/dist"
                    if (Test-Path "$src/browser") { $src = "$src/browser" }
                    Copy-Item "$src/*" "$d/web" -Recurse
