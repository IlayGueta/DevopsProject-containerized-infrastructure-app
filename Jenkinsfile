def appName = "ilay-infrastructure-api"
def repo = "ilaygueta"  // Replace with your DockerHub username
def appimage = "${repo}/${appName}"
def apptag = "${env.BUILD_NUMBER}"
def buildStatus = 'FAILURE'

try {
    podTemplate(
        containers: [
            containerTemplate(
                name: 'jnlp',
                image: 'jenkins/inbound-agent',
                ttyEnabled: true
            ),
            containerTemplate(
                name: 'docker',
                image: 'docker:26-dind',
                privileged: true,
                args: '--storage-driver=vfs --host=tcp://0.0.0.0:2375'
            ),
            containerTemplate(
                name: 'trivy',
                image: 'aquasec/trivy:latest',
                command: 'cat',
                ttyEnabled: true
            ),
            containerTemplate(
                name: 'helm',
                image: 'alpine/helm:3.17.3',
                command: 'cat',
                ttyEnabled: true
            ),
            containerTemplate(
                name: 'sonar',
                image: 'sonarsource/sonar-scanner-cli:latest',
                command: 'cat',
                ttyEnabled: true
            ),
        ],
        volumes: [
            emptyDirVolume(mountPath: '/var/run', memory: false)
        ]
    ) {
        node(POD_LABEL) {
            stage('checkout') {
                container('jnlp') {
                    checkout scm
                }
            } // end chackout

            stage('Build & Code Quality') {
                parallel(
                    'Build Docker Image': {
                        container('docker') {
                            echo "Building docker image..."
                            sh "docker build -t ${appimage}:${apptag} ."
                        }
                    },
                    'Trivy Scan': {
                        container('trivy') {
                            echo "Running Trivy scan..."
                            sh "trivy fs --severity HIGH,CRITICAL --exit-code 1 ."
                        }
                    },
                    'SonarQube Scan': {
                        container('sonar') {
                            withCredentials([
                                string(
                                    credentialsId: 'sonar-token',
                                    variable: 'SONAR_TOKEN'
                                )
                            ]) {

                                withEnv([
                                    'SONAR_HOST_URL=http://host.docker.internal:9000'
                                ]) {
                                    echo "Running SonarQube analysis..."

                                    sh '''
                                    sonar-scanner \
                                        -Dsonar.projectKey=infrastructure-api-ci-pipeline \
                                        -Dsonar.sources=.
                                    '''    
                                }
                            }
                        }
                    }
                )
            }
            stage('Smoke Test') {
                container('docker') {
                    withEnv(["SMOKE_IMAGE=${appimage}:${apptag}"]) {
                        sh '''
                            set -eu
                            container_id=$(docker run -d "$SMOKE_IMAGE")
                            trap 'docker rm -f "$container_id" >/dev/null' EXIT

                            for attempt in 1 2 3 4 5 6 7 8 9 10; do
                                if docker exec "$container_id" python -c '
                                    |from urllib.request import urlopen
                                    |import json

                                    |with urlopen("http://127.0.0.1:5000/health", timeout=2) as response:
                                    |    healthy = response.status == 200 and json.load(response).get("status") == "healthy"
                                    |    raise SystemExit(0 if healthy else 1)
                                |' 2>/dev/null; then
                                    echo "Smoke test passed"
                                    exit 0
                                fi
                                sleep 1
                            done

                            echo "Smoke test failed: /health did not return a healthy response"
                            exit 1
                        '''.stripMargin()
                    }
                }
            }

            stage('Push') {
                container('docker') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'dockerhub',
                            usernameVariable: 'USERNAME',
                            passwordVariable: 'PASSWORD'
                        )
                    ]) {
                        echo "Pushing image with username ${env.USERNAME}"

                        sh 'echo "$PASSWORD" | docker login -u "$USERNAME" --password-stdin'
                        sh "docker push ${appimage}:${apptag}"
                    }        
                } // end push
            }

            stage('Deploy') {
                withEnv(["APP_NAME=${appName}", "IMAGE_REPO=${appimage}", "IMAGE_TAG=${apptag}"]) {

                    container('jnlp') {
                        dir('gitops') {
                            deleteDir()
                        }

                        sh '''
                            set -eu

                            git -c http.sslVerify=true clone --branch main \
                              https://github.com/IlayGueta/DevopsProject-infrastructure-GitOps.git gitops

                            mkdir -p gitops/systems/hr/dev
                        '''
                    }

                    container('helm') {
                        sh '''
                            set -eu

                            helm template "$APP_NAME" ./chart \
                              -f ./chart/values-dev.yaml \
                              --namespace hr \
                              --set-string image.repository="$IMAGE_REPO" \
                              --set-string image.tag="$IMAGE_TAG" \
                              > "gitops/systems/hr/dev/$APP_NAME.yaml"
                        '''
                    }

                    container('jnlp') {
                        withCredentials([
                            gitUsernamePassword(
                                credentialsId: 'github',
                                gitToolName: 'Default'
                            )
                        ]) {
                            sh '''
                                set -eu
                                cd gitops

                                git config user.name "Jenkins"
                                git config user.email "jenkins@ci.local"

                                git add "systems/hr/dev/$APP_NAME.yaml"

                                if git diff --cached --quiet; then
                                    echo "No changes to commit"
                                    exit 0
                                fi

                                git commit -m "Deploy $APP_NAME:$BUILD_NUMBER to hr/dev"
                                git -c http.sslVerify=true push origin main
                            '''
                        }
                    }
                }
            }
        }
    }
    buildStatus = currentBuild.currentResult
} catch (org.jenkinsci.plugins.workflow.steps.FlowInterruptedException err) {
    buildStatus = err.result.toString()
    throw err
} finally {
    slackSend(
        message: "${env.JOB_NAME} #${env.BUILD_NUMBER} | ${buildStatus} | <${env.BUILD_URL}console|Open build log>",
        failOnError: false
    )
}
