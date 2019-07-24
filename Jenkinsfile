#!groovy

import groovy.json.JsonSlurper
import java.net.URL

pipeline {
     agent any

     stages {

          stage("Compile") {
                steps {
                    sh "mvn clean package -DskipTests=true"
                }
          }

          stage("Unit test") {
                steps {
                    sh "mvn test"
                }
          }

          stage("Deploy") {
                when {
                    branch 'master'
                }
                steps {
                    sh "rsync -azvh target/gs-spring-boot-0.1.0.jar betbull@192.168.34.50:/home/betbull/wynn/wynn-service"
                    sh "rsync -azvh target/gs-spring-boot-0.1.0.jar betbull@192.168.34.52:/home/betbull/meliora/wynn-service"
                }
          }

          stage("Restart") {
                when {
                    branch 'develop'
                }
                steps {
                    sh 'ssh -o StrictHostKeyChecking=no betbull@192.168.34.50 sh /home/betbull/wynn/bin/restart-wynn-service.sh'
                    sh 'ssh -o StrictHostKeyChecking=no betbull@192.168.34.52 sh /home/betbull/meliora/bin/restart-wynn-service.sh'
                }
          }

     }
}
