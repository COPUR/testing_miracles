#!groovy

import groovy.json.JsonSlurper
import java.net.URL

pipeline {
     agent any
     tools {
             maven 'Maven 3.5.4'
         }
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
                    sh "java -jar gs-spring-boot-0.1.0.jar &"
                }
          }

     }
}
