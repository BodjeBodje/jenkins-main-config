pipeline {
    agent any
    parameters {
        string(name: 'IMAGE_TAG', defaultValue: '', description: 'Docker image tag')
    }

    stages {
        stage('Update image') {
            steps {
                sh "echo '${IMAGE_TAG}'"
                sh 'cat deployment.yml'
                sh "sed -i 's/jenkins-main.*/jenkins-main:${IMAGE_TAG}/g' deployment.yml"
                sh 'cat deployment.yml'
            }
        }
        stage('login & add & commit') {
            steps {
                sh 'git config --global user.email bouriahdiallo93@gmail.com'
                sh 'git config --global user.name "BodjeBodje"'
                
                sh 'git add deployment.yml'
                sh "git commit -m 'update image tag $IMAGE_TAG'"
                withCredentials([usernamePassword(credentialsId: 'github2-main', passwordVariable: 'pswdd', usernameVariable: 'usname')]) {
                    sh 'git push https://$usname:$pswdd@github.com/BodjeBodje/jenkins-main-config.git HEAD:main'
            }
        }
    }
        stage('Cleaning Workspace') {
            steps {
                cleanWs()
            }
        }
}
}
