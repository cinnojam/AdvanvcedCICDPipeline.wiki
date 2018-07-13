# GoCD POC Implementation
## Pipelines
![GoCD Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd.PNG)
## Pipeline Stage Details
![GoCD Stage Details Grid](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd_stages.PNG)
# GoCD Installation and Configuration Notes
## Install, Docker
### Server
* See full [GoCD server running on docker](https://hub.docker.com/r/gocd/gocd-server/) instructions
1. docker pull gocd/gocd-server:v18.6.0
2. docker run -d -p8153:8153 -p8154:8154 gocd/gocd-server:v18.6.0
    1. -e GOCD_PLUGIN_INSTALL_mvn-plugin=https://github.com/ruckc/gocd-maven-plugin/releases/download/0.1.1/gocd-maven-
    2. -e GOCD_PLUGIN_INSTALL_dkr-plugin=https://github.com/manojlds/gocd-docker/releases/download/0.1.27/docker-task-assembly-0.1.27.jar
### Agent
* See full [GoCD agent running on docker](https://hub.docker.com/r/gocd/gocd-agent-alpine-3.5/) instructions
1. docker pull gocd/gocd-agent-alpine-3.5:v18.6.0
2. docker run -d -e GO_SERVER_URL=https://localhost:8154/go gocd/gocd-agent-alpine-3.5:v18.6.0
## Install, windows
* See full [GoCD windows server install instructions](https://docs.gocd.org/current/installation/install/server/windows.html)
* See full [GoCD windows agent install instructions](https://docs.gocd.org/current/installation/install/agent/windows.html)
1. Download
    1. https://download.gocd.org/binaries/18.6.0-6883/win/go-server-18.6.0-6883-jre-64bit-setup.exe
    2. https://download.gocd.org/binaries/18.6.0-6883/win/go-agent-18.6.0-6883-jre-64bit-setup.exe
2. Install
    1. go-server-18.6.0-6883-jre-64bit-setup.exe /S /GO_SERVER_JAVA_HOME=<PATH_TO_JAVA_HOME> /D=d:\gocd\server
    2. go-agent-18.6.0-6883-jre-64bit-setup.exe /S /GO_SERVER_JAVA_HOME=<PATH_TO_JAVA_HOME> /SERVERURL="https://127.0.0.1:8154/go" /D=d:\gocd\agent
3. Add plugins: place plugin jars in the "<server installation directory>/plugins/external"
    1. https://github.com/ruckc/gocd-maven-plugin/releases/download/0.1.1/gocd-maven-
    2. https://github.com/manojlds/gocd-docker/releases/download/0.1.27/docker-task-assembly-0.1.27.jar
4. Start/Stop
    1. Windows: start / stop the "Go Agent" and "Go Server" services
    * OR
    2. start-server.bat / stop-server.bat
    3. start-agent.bat / stop-agent.bat
## Tips & Tricks
1. Fan-in: create 1 pipeline with multiple "pipeline" materials
2. Fan-out: create multiple pipelines with the same pipeline material
3. Programmatic trigger of a manual step
    1. Template: curl --data "" https://user:password@Go_CD_Host:GO_CD_Port/go/run/pipeline_name/pipeline_instance/stage_name
    2. IT  Approval Stage: curl --data "" https://localhost:8154/go/run/PortfolioManagement-test/18/ProjectTeamRequest4Approval -k -H "Confirm: true"
    3. Biz Approval Stage: curl --data "" https://localhost:8154/go/run/PortfolioManagement-test/18/BusinessApproval -k -H "Confirm: true"
## Results
1. Audit Trail: Trace the origin of an item deployed to production
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_audittrail_assetorigin.PNG)
2. Audit Trail: who approved a stage
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_audittrail_businessapproval.PNG)
3. Audit Trail: what, if any, changes were made to a pipeline
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_audittrail_pipelinechanges-1.PNG)
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_audittrail_pipelinechanges-2.PNG)
4. Notifications
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_notification.PNG)
5. Approvals: One approval for many deployable components
![GoCD Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd.PNG)
6. Approvals: Business friendly interface for notification and approval
7. Security: Role based access to view, trigger, and change pipelines
    1. Admins - all access
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_admins.PNG)
    2. Developers - Cant create/updates pipelines
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_developers.PNG)
    3. Business - Can only see "production" pipeline, can approve the "Business Approval" stage
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_audittrail_businessapproval.PNG)
    4. Auditors - Read only access to all pipelines
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_auditors.PNG)