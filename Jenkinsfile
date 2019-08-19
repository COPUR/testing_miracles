pipeline {
     agent any

     stages {

          stage("Compile") {
                steps {
                    sh "/opt/maven/bin/mvn clean package -DskipTests=true"
                }
          }

          stage("Unit test") {
                steps {
                    sh "/opt/maven/bin/mvn test"
                }
          }

          stage("Deploy") {
                when {
                    branch 'master'
                }
                steps {
                   withEnv(['JENKINS_NODE_COOKIE=dontkill']) {
                        sh "rsync -azvh target/gs-spring-boot-0.1.0.jar /var/lib/jenkins/jobs/testingMiracles/scripts"
                        sh "sh /var/lib/jenkins/jobs/testingMiracles/scripts/start.sh"
                   }
                }
          }

     }
}
