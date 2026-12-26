pipeline {
    agent any

    stages {
        stage('Update image') {
            steps {
                
                sh "echo '${IMAGE_TAG}'"
                sh " 's/jenkins-main-config.*/jenkins-main-config:${IMAGE_TAG}' deployment.yml"
            }
        }
    }
}
