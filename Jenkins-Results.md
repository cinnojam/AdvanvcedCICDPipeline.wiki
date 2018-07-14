# Jenkins POC Implementation
## Pipelines
![Jenkins Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-jenkins.PNG)
## Pipelines: History
![Jenkins Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-jenkins-all.PNG)
1. **The above illustrates the main problem with Jenkins as a Continuous Delivery Pipeline.** 
    1. The out of the box "wait for approval" function is very weak. No authorizations are supported. Custom work can be implemented to trigger a manual approval remotely via HTTP Post.
    2. Pipelines that are "waiting" are still active and take up a build executor slot. I want to be able to push any potentially releasable increment at any time. This is not reasonable given this implementation.
## Jenkins POC Results
1. Audit Trail: Trace the origin of an item deployed to production
    1. Pipeline to pipeline dependencies are not visualized. Tracing a production pipeline to source requires a user to trace the dependencies to the source.
    2. Jenkins provides SCM revision and code change information for pipelines triggered from source.
    3. Jenkins provides pipeline instance information for build triggered from other pipelines.
2. Audit Trail: who approved a stage
    1. Nothing out of the box
    2. Requires custom development
3. Audit Trail: what, if any, changes were made to a pipeline
    1. Pipeline script in Jenkins configuration: None
    2. Pipeline script in SCM: SCM revisions will track pipeline revisions and comments.
4. Notifications
5. Approvals: One approval for many deployable components
![Jenkins Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-jenkins.PNG)
    1. fan-in is supported through multiple job triggers
    2. fan-in is not visualized very well, thus the above diagram
6. Approvals: Business friendly interface for notification and approval
7. Security: Role based access to view, trigger, and change pipelines
    1. Admins - all access
    2. Developers - Cant create/updates pipelines
    3. Business - Can only see "production" pipeline, can approve the "Business Approval" stage
    4. Auditors - Read only access to all pipelines
