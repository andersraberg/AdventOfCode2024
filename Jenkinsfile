node {
    env.GRADLE_USER_HOME = "${WORKSPACE}/.gradle"

    git 'https://github.com/andersraberg/AdventOfCode2024.git'

    dir('../common-catalog') {
        git 'https://github.com/andersraberg/common-catalog.git'
    }

    stage('Build') {
        sh './gradlew build --profile --configuration-cache --build-cache'
    }

    stage('Run') {
        sh './gradlew run'
    }

    stage('Code coverage') {
        sh './gradlew jacocoTestReport --configuration-cache --build-cache'

        recordCoverage tools: [
            [parser: 'JACOCO', pattern: '**/build/reports/jacoco/test/jacocoTestReport.xml'] 
        ]	

    }

    stage('Sonar') {
        withSonarQubeEnv() {
            sh './gradlew sonar -Dsonar.projectKey=AdventofCode2024 --configuration-cache --build-cache'
        }
    }
}
