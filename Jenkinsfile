#!groovy

import groovy.json.JsonSlurper
import java.net.URL

pipeline {
     agent any

     stages {

          stage("Compile") {
                steps {
                    sh "mvnw clean package -DskipTests=true"
                }
          }
          stage("Unit test") {
                steps {
                    sh "mvnw test"
                }
          }

          stage("Deploy") {
                when {
                    branch 'master'
                }
                steps {
                    sh "ps -ef | grep gs-spring-boot-0.1.0.jar | grep -v grep | awk '{print $2}' | xargs kill -15"
                    sh "sleep 5"
                    sh "java -jar gs-spring-boot-0.1.0.jar &"
                }
          }

     }
}
