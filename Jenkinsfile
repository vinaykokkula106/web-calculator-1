pipeline {
    agent any
    tools {
        maven 'maven'
    }
    stages {
        stage('checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/vinaykokkula106/web-calculator-1.git'
            }
        }
        stage ('build') {
            steps {
                sh 'mvn clean install'
                }
        }
        stage ('quality-analysis') {
            steps {
                withSonarQubeEnv(
                    installationName: 'sonar',
                    credentialsId: 'sonar-token')
                    {
                   sh "mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar"
                    }
            }
        }
        stage ('quality-analysis-sonar2') {
            steps {
                withSonarQubeEnv(
                    installationName: 'sonar2',
                    credentialsId: 'sonar-token2')
            {
                sh "mvn clean verify org.sonarsource.scanner.maven:sonar-maven-plugin:sonar"
            }
            }
        }
        stage("publish-to-nexus"){
            steps{
                withCredentials([usernamePassword(
                    credentialsId: 'nexus',
                    usernameVariable:'NEXUS_USERNAME',
                    passwordVariable: 'NEXUS_PASSWORD'
                    )]){
                        sh '''
                        mvn deploy -s settings.xml
                        '''
                    }
            }
        }
    }
}
