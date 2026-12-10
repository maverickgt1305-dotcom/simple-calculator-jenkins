pipeline {
    agent any

    tools {
        jdk 'JDK-25'      // must match the name in Manage Jenkins > Tools
        maven 'Maven'
    }

    environment {
        DOCKER_REPO   = 'abdulrahman1305/addition-project'
        DOCKER_EXE    = 'C:\\Users\\ABDUL RAHMAN MR\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        DOCKER_CONFIG = "${WORKSPACE}\\.docker"   // avoids SYSTEM-account credential store issues
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Maven Build and Test') {
            steps { bat 'mvn clean package' }
            post {
                always { junit '**/target/surefire-reports/*.xml' }
            }
        }

        stage('Docker Image Build') {
            steps {
                bat '"%DOCKER_EXE%" build -t %DOCKER_REPO%:%BUILD_NUMBER% -t %DOCKER_REPO%:latest .'
            }
        }

        stage('Docker Hub Login and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    powershell '''
                        New-Item -ItemType Directory -Force -Path $env:DOCKER_CONFIG | Out-Null

                        Write-Host "Logging in to Docker Hub as $env:DOCKER_USERNAME"
                        $env:DOCKER_PASSWORD | & $env:DOCKER_EXE login --username $env:DOCKER_USERNAME --password-stdin
                        if ($LASTEXITCODE -ne 0) { throw "Docker Hub login failed" }

                        & $env:DOCKER_EXE push "${env:DOCKER_REPO}:${env:BUILD_NUMBER}"
                        if ($LASTEXITCODE -ne 0) { throw "Push of build-number tag failed" }

                        & $env:DOCKER_EXE push "${env:DOCKER_REPO}:latest"
                        if ($LASTEXITCODE -ne 0) { throw "Push of latest tag failed" }

                        Write-Host "Both images pushed successfully"
                    '''
                }
            }
            post {
                always {
                    bat '"%DOCKER_EXE%" logout'
                }
            }
        }
    }

    post {
        success { echo 'SUCCESS: Docker images pushed to Docker Hub!' }
        failure { echo 'FAILURE: Check Console Output.' }
    }
}
