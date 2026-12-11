pipeline{
    agent any

    stages{
        stage('Git checkout'){
            steps {
                git branch: 'master', url: 'https://github.com/venkat8977/jenkins-tomcat.git'
            }  
        }
        stage('maven build'){
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Build Docker Image'){
            steps {
                sh 'docker build -t my-app .'
            }
        }
        stage('Docker Deploy'){
            steps{
                sh 'docker rm -f tomy || true'
                sh 'docker run -d -p 8081:8080 --name tomy my-app'
            }
        }
        stage('push to docker hub'){
            steps{
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', passwordVariable: 'DOCKER_PASS', usernameVariable: 'DOCKER_USER')]) {
                    sh'''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker tag my-app "$DOCKER_USER/my-app:latest"
                        docker push "$DOCKER_USER/my-app:latest"
                        docker logout
                    '''
                }
            }
        }
    }
}    
