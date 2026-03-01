pipeline {
  agent any

  environment {
    APP_NAME = "vehiculosBuild"
    TOMCAT_CONTAINER = "tomcat"
    TOMCAT_IMAGE = "tomcat:10.1-jdk17"
    HOST_PORT = "9090"
    CONTAINER_PORT = "8080"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build WAR') {
      steps {
        sh 'chmod +x mvnw || true'
        sh './mvnw -q -DskipTests clean package'
        sh 'ls -lh target/*.war'
      }
    }

    stage('Deploy on Tomcat (Docker)') {
      steps {
        sh '''
          set -e

          # Si existe contenedor anterior, eliminarlo
          docker rm -f ${TOMCAT_CONTAINER} >/dev/null 2>&1 || true

          # Levantar Tomcat en 9090 (Jenkins usa 8080)
          docker run -d --name ${TOMCAT_CONTAINER} -p ${HOST_PORT}:${CONTAINER_PORT} ${TOMCAT_IMAGE}

          # Copiar WAR al webapps
          WAR_FILE=$(ls target/*.war | head -n 1)
          docker cp "$WAR_FILE" ${TOMCAT_CONTAINER}:/usr/local/tomcat/webapps/${APP_NAME}.war

          # Reiniciar para desplegar
          docker restart ${TOMCAT_CONTAINER}

          # Esperar un poco
          sleep 10

          # Validación rápida
          curl -i http://localhost:${HOST_PORT}/${APP_NAME}/ | head -n 20
        '''
      }
    }
  }

  post {
    always {
      sh 'docker ps -a || true'
    }
  }
}