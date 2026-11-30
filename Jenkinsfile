pipeline {
    agent any
    
    environment {
        DOCKER_HUB_USER = 'arijselmi' 
    }

    stages {
        stage('Checkout') {
    steps {
        checkout scm
    }
}
stage('Build Backend') {
    steps {
        dir('backend') {
            sh 'mvn clean package -DskipTests'
        }
    }
}

        // --- NOUVEAUX STAGES À AJOUTER ---

        stage('Création de l\'image Docker') {
            steps {
                dir('backend') {
                    sh 'docker build -t $DOCKER_HUB_USER/studentmang-app:$BUILD_NUMBER -t $DOCKER_HUB_USER/studentmang-app:latest .'
                }
            }
        }

        stage('Push de l\'image sur Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh "echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin"
                    sh "docker push $DOCKER_HUB_USER/studentmang-app:$BUILD_NUMBER"
                    sh "docker push $DOCKER_HUB_USER/studentmang-app:latest"
                }
            }
        }
    }
}
