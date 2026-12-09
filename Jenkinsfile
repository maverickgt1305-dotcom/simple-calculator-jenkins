pipeline {
    agent any

    tools {
        jdk 'JDK-25'
        maven 'Maven'
    }

    environment {
        DOCKER_REPO = 'abdulrahman1305/simple-calculator'
        DOCKER_EXE = 'C:\\Users\\ABDUL RAHMAN MR\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and testing...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo 'Publishing Unit Test results...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image...'
                bat '"%DOCKER_EXE%" build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker Image...'
                bat '"%DOCKER_EXE%" tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }

        stage('Docker Hub Credential Verification') {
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
                        echo Checking Docker Hub authentication...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | & $env:DOCKER_EXE login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 (
                            echo Docker authentication failed!
                            exit /b 1
                        )

                        echo Docker authentication successful!

                        "%DOCKER_EXE%" logout

                        exit /b 0
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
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
                            echo Build-number image push failed!
                            "%DOCKER_EXE%" logout
                            exit /b 1
                        )

                        echo Pushing latest image...
                        "%DOCKER_EXE%" push %DOCKER_REPO%:latest

                        if errorlevel 1 (
                            echo Latest image push failed!
                            "%DOCKER_EXE%" logout
                            exit /b 1
                        )

                        echo Both images pushed successfully!

                        "%DOCKER_EXE%" logout

                        exit /b 0
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build, SonarQube analysis and Docker deployment completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
