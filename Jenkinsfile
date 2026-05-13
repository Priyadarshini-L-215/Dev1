pipeline{
    agent any
    environment{
            DOCKERHUB_CREDENTIALS='Docker-credentials'
            IMAGE_NAME='priyadrshini/new_image'
        }
        stages{
            stage('Build java Application'){
                steps{
                    bat 'javac Hello.java'
                }
            }
            stage('Run java Application'){
                steps{
                bat 'java Hello'
                }
            }
            stage('Build Image'){
                steps{
                bat 'docker build -t %IMAGE_NAME%:latest .'
                }
            }
            stage('Login to DockerHub'){
                steps{
                    withcredentials([usernamePassword(
                        credentialsId:'Docker-credentials',
                        usernameVariable:'USER',
                        passwordVariable:'PASS')]){
                            bat 'echo %PASS% |docker login -u %USER%--password--stdin'
                        }
                    
                }
            }
            stage('Push Docker Image'){
                steps{
                    bat 'docker push %IMAGE_NAME%:latest'
                }
            }
        }



    }
