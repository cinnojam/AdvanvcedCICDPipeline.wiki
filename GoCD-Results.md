# GoCD POC Implementation
## Pipelines
### One Instance
![GoCD Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd.PNG)
### Pipelines: History
![GoCD Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd-all.PNG)
## Pipeline Stage Details
![GoCD Stage Details Grid](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd_stages.PNG)
# GoCD POC Results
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
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_approval.PNG)
![GoCD Pipeline Visual](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc-gocd.PNG)
6. Approvals: Business friendly interface for notification and approval
7. Security: Role based access to view, trigger, and change pipelines
    1. Admins - all access
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_admins.PNG)
    2. Developers - Cant create/updates pipelines
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_developers.PNG)
    3. Business - Can only see "production" pipeline, can approve the "Business Approval" stage
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_business.PNG)
    4. Auditors - Read only access to all pipelines
![](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/gocd_security_auditors.PNG)
