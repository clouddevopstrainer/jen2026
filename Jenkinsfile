pipeline {
    agent any
    options { skipDefaultCheckout(true); disableConcurrentBuilds() }
    triggers { githubPush() }
    stages {
        stage('Git Checkout') { steps { checkout scm } }
        stage('Verify Tools') { steps { sh 'git --version && java -version && mvn -version' } }
        stage('Build and Test') {
            steps { sh 'mvn -B clean verify' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar'
                }
            }
        }
        stage('Quality Gate') {
            steps { timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true } }
        }
        stage('Archive') { steps { archiveArtifacts artifacts: 'target/*.jar,target/site/jacoco/**', fingerprint: true } }
    }
}
