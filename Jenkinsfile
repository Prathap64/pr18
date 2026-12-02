pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Compiling Java Application'
                bat '''
                    if exist App.java (
                        javac App.java
                    ) else (
                        echo App.java not found
                        exit /b 1
                    )
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Running Tests'
                bat '''
                    if exist AppTest.java (
                        javac -cp . AppTest.java
                        java -cp . AppTest
                    ) else (
                        echo AppTest.java not found; skipping test compilation
                    )
                '''
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Application'
                bat 'java -cp . App'
            }
        }
    }

    post {
        success {
            echo 'CI Pipeline succeeded'
        }
        failure {
            echo 'CI Pipeline failed'
        }
    }
}
