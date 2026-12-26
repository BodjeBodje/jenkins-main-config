pipeline {
    agent any

    stages {
        stage('Update image') {
            steps {
                
                sh "echo '${IMAGE_TAG}'"
                cat deployment.yml
                sh "sed -i 's/jenkins-main-config.*/jenkins-main-config:${IMAGE_TAG}' deployment.yml"
                cat deployment.yml
            }
        }
    }
}
