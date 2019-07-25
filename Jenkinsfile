pipeline {
     agent any
     stages {

          stage("Compile") {
                steps {
                    sh "./mvnw clean package -DskipTests=true"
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
