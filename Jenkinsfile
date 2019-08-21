pipeline {
     agent any
     parameters {
                  gitParameter name: 'REVISION',
                               type: 'PT_REVISION',
                               defaultValue: 'master',
                               description: 'Automated revision to be deployed'
     }
     stages {

            stage('Checkout') {
                             steps {
                             echo "Building configuration: ${params.REVISION}"


                                             checkout([$class: 'GitSCM',
                                                       branches: [[name: "${params.REVISION}"]],
                                                       doGenerateSubmoduleConfigurations: false,
                           extensions: [],
                           gitTool: 'Default',
                           submoduleCfg: [],
                           userRemoteConfigs: [[url: 'https://github.com/COPUR/testing_miracles.git',credentialsId:'cc7f9b67-8047-4f28-8082-a440e70e946e']]
                                                     ])
                                         }
                      }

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
                        sh "rsync -azvh target/gs-spring-boot-0.1.0.jar /var/lib/jenkins/jobs"
                        sh "rsync -azvh /var/lib/jenkins/jobs/yml/${params.REVISION}.yml /var/lib/jenkins/jobs"
                        sh "mv /var/lib/jenkins/jobs/yml/${params.REVISION}.yml /var/lib/jenkins/jobs/config.yml"
                        sh "sh /var/lib/jenkins/jobs/start.sh"
                   }
                }
          }

     }
}
