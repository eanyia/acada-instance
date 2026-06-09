pipeline{
    agent any
    tools{
        maven 'mvn_3.9'
    }
    environment{
        deploy_DB= "true"
        DB_HOST   = "18.191.228.137"
        APP_HOST  = "18.217.37.63"
    }
    stages{
        stage("Github Checkout"){
            steps{
                git branch: 'main', url: 'https://github.com/eanyia/acada-instance.git'
            }
        }
        stage("Sonar Scan"){
            steps{
                withCredentials([string(credentialsId: 'sonar_token', variable: 'SONAR_TOKEN')]) {
                  sh """
                    mvn clean verify sonar:sonar \
                    -Dsonar.projectKey=acada-webapp \
                    -Dsonar.projectName='acada-webapp' \
                    -Dsonar.host.url=http://18.117.217.0:9000 \
                    -Dsonar.token=${SONAR_TOKEN}
                  """
                }
            }
        }
        stage("Maven Packaging"){
            steps{
                // sh 'docker run --rm -v ./:/tmp/acada-webapp -w /tmp/acada/webapp maven:latest mvn clean package && echo "Build Successful"'
                sh 'mvn clean package'
            }
        }
        stage("Image Build and Push"){
            steps{
               withCredentials([usernamePassword(credentialsId: 'ea227241-287a-4d00-9ec1-41624eb76aed', passwordVariable: 'DOCKERHUB_PASS', usernameVariable: 'DOCKERHUB_USER')]) {
                   sh 'echo ${DOCKERHUB_PASS} | docker login -u ${DOCKERHUB_USER} --password-stdin'
                }
                sh 'docker build -t eanyia/acada-webapp:vs1.1 .'
                sh 'docker push eanyia/acada-webapp:vs1.1'
            }
        }
        stage ("Archive Artefacts"){
            steps{
                withCredentials([usernamePassword(credentialsId: 'nexus-cred', passwordVariable: 'NEXUS_PASSWORD', usernameVariable: 'NEXUS_USER')]) {
                   sh 'mvn deploy -Drepo.login=${NEXUS_USER} -Drepo.pwd=${NEXUS_PASSWORD} -s settings.xml'
                }
                
            }
        }
        stage("Deploy: DB"){
            steps{
                script{
                    if(deploy_DB == "true"){
                        withCredentials([usernamePassword(credentialsId: 'DB-Password', passwordVariable: 'POSTGRES_PASS', usernameVariable: 'POSTGRES_USER')]) {
                            sh """
                            echo 'POSTGRES_USER=${POSTGRES_USER}'      > .env
                            echo 'POSTGRES_PASSWORD=${POSTGRES_PASS}' >> .env
                            """
                        }
                        withCredentials([sshUserPrivateKey(credentialsId: 'DB-HOST', keyFileVariable: 'DB_SSH_KEY', usernameVariable: 'DB_SSH_USER')]) {
                            sh "ssh -o StrictHostKeyChecking=no -i ${DB_SSH_KEY} ${DB_SSH_USER}@${DB_HOST} 'mkdir -p ~/web-app-db/'"
                            sh "scp -o StrictHostKeyChecking=no -i ${DB_SSH_KEY} .env init-db.sql ${DB_SSH_USER}@${DB_HOST}:~/web-app-db/"
                        sh """
                          ssh -o StrictHostKeyChecking=no -i ${DB_SSH_KEY} ${DB_SSH_USER}@${DB_HOST} '
                            docker rm -f acada-postgres || true
                            docker run -d \\
                              --name acada-postgres \\
                              -p 5432:5432 \\
                              -v ~/web-app-db/init-db.sql:/docker-entrypoint-initdb.d/init-db.sql \\
                              --env-file ~/web-app-db/.env \\
                              postgres:15-alpine
                           '
                         """
                        }
                    }
                }
            }

        }
        stage("Deploy App"){
            steps{
                withCredentials([
                    usernamePassword(credentialsId: 'ea227241-287a-4d00-9ec1-41624eb76aed', passwordVariable: 'DOCKERHUB_PASS', usernameVariable: 'DOCKERHUB_USER'),
                    usernamePassword(credentialsId: 'DB-Password', passwordVariable: 'POSTGRES_PASS', usernameVariable: 'POSTGRES_USER')
                    ]){
                      sh """
                    echo 'DB_HOST=${DB_HOST}'           > .env
                    echo 'DB_PORT=5432'                >> .env
                    echo 'DB_NAME=acada_db'            >> .env
                    echo 'DB_USERNAME=${POSTGRES_USER}' >> .env
                    echo 'DB_PASSWORD=${POSTGRES_PASS}' >> .env
                      """
                      withCredentials([sshUserPrivateKey(credentialsId: 'DB-HOST', keyFileVariable: 'APP_SSH_KEY', usernameVariable: 'APP_SSH_USER')]) {
                        sh "ssh -o StrictHostKeyChecking=no -i ${APP_SSH_KEY} ${APP_SSH_USER}@${APP_HOST} 'mkdir -p ~/web-app/'"
                        sh "scp -o StrictHostKeyChecking=no -i ${APP_SSH_KEY} .env ${APP_SSH_USER}@${APP_HOST}:~/web-app/"
                        sh """
                          ssh -o StrictHostKeyChecking=no -i ${APP_SSH_KEY} ${APP_SSH_USER}@${APP_HOST} \
                            'echo ${DOCKERHUB_PASS} | docker login -u ${DOCKERHUB_USER} --password-stdin && \
                            docker rm -f acada-webapp || true && \
                            docker pull eanyia/acada-webapp:vs1.1 && \
                            docker run -d \\
                              --name acada-webapp \\
                              -p 8080:8080 \\
                              --env-file ~/web-app/.env \\
                              eanyia/acada-webapp:vs1.1'
                        """
                    }
                }
            }
        }
    }
}
