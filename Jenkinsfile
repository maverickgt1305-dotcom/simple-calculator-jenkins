pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven'
    }

    environment {
        DOCKER_REPO = 'abdulrahman1305/addition-project'
        DOCKER_EXE = 'C:\\Users\\ABDUL RAHMAN MR\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build and Test') {
            steps {
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                bat '"%DOCKER_EXE%" build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Image Tag') {
            steps {
                bat '"%DOCKER_EXE%" tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off

                        echo Logging in to Docker Hub...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | & $env:DOCKER_EXE login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 (
                            echo Docker login failed!
                            exit /b 1
                        )

                        echo Docker login successful!

                        echo Pushing build-number image...
                        "%DOCKER_EXE%" push %DOCKER_REPO%:%BUILD_NUMBER%

                        if errorlevel 1 (
                            "%DOCKER_EXE%" logout
                            exit /b 1
                        )

                        echo Pushing latest image...
                        "%DOCKER_EXE%" push %DOCKER_REPO%:latest

                        if errorlevel 1 (
                            "%DOCKER_EXE%" logout
                            exit /b 1
                        )

                        echo Both images pushed successfully!

                        "%DOCKER_EXE%" logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Docker images pushed to Docker Hub!'
        }
        failure {
            echo 'FAILURE: Check Console Output.'
        }
    }
}
