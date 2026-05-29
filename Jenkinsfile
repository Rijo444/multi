pipeline {
    agent any

    stages {

        stage('Test') {
            steps {
                echo 'Jenkins Multibranch Working!'
                echo "Current branch: ${env.BRANCH_NAME}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline Success!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
    }
}
