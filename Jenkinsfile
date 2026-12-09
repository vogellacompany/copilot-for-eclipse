// Builds the plugin and publishes the newest p2 site to https://www.vogella.com/copilot/.
pipeline {
    agent {
        label 'built-in'
    }
    options {
        timeout(time: 45, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '5'))
        disableConcurrentBuilds()
    }
    triggers {
        githubPush()
        pollSCM('H/15 * * * *')
    }
    tools {
        jdk 'Java 21 Temurin'
    }
    environment {
        DEPLOY_HOST = 'vogella.com'
        DEPLOY_DIR = '/var/www/vhosts/vogella/www/copilot/'
    }
    stages {
        stage('Build') {
            steps {
                dir('com.microsoft.copilot.eclipse.core/copilot-agent') {
                    sh 'npm i -f'
                }
                sh './mvnw -B -ntp -U clean verify -DskipTests -Dtycho.baseline.replace=none'
            }
        }
        stage('Deploy') {
            steps {
                // --delay-updates swaps the files in at the end, so p2 never reads a half-written site
                sh '''
                    ssh -o StrictHostKeyChecking=no "jenkins@$DEPLOY_HOST" "mkdir -p $DEPLOY_DIR"
                    rsync -rltz --delete --delay-updates --no-perms --no-owner --no-group \
                        -e 'ssh -o StrictHostKeyChecking=no' \
                        com.microsoft.copilot.eclipse.repository/target/repository/ "jenkins@$DEPLOY_HOST:$DEPLOY_DIR"
                '''
            }
        }
    }
}
