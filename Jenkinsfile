pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp"
        IMAGE_TAG  = "latest"
    }

    options {
	skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/madhurya25work-lab/springboot-forked.git'
            }
        }

        stage('Build') {
    steps {
        sh '''
        docker run --rm \
          -v $PWD:/app \
          -w /app \
          maven:3.9.11-eclipse-temurin-17 \
          mvn clean package
        '''
    }
}
        }

	stage('Docker Check') {
    steps {
        sh 'docker --version'
    }
}
        stage('Docker Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                trivy image \
                --severity CRITICAL \
                --exit-code 1 \
                ${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar'
            }
        }
    }
}