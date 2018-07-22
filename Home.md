# Advanced Pipelines POC
## Goals:
1. Enable the business to decide when to go live with a feature, without having to ask for permission from core IT or the software development team. It is up to the product team to decide if it makes sense to deploy hourly, daily, or monthly.
2. Provide a CI/CD pipeline for a SOX compliant application
3. Remove the need for manual ticketing/audit tracking/release steps.
4. Bonus Points: First class support for cloud and CD concepts (e.g. Blue-green deployment, canary release, cluster management, etc) 

## Pipeline steps
1. The product team delivers several separately deploy-able components in support of a feature (CI/CD steps through user acceptance testing environments).
2. The product team informs the business approver(s) that a feature is ready (notification step).
3. Business agrees that the feature is ready (approval step).
4. The components that support the feature are deployed to production.

### Abstract View of the CI/CD/CD Pipeline
![Abstract Pipeline View](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-abstract.PNG)

### POC CI/CD/CD Pipeline
![POC Pipeline View](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipeline-poc.PNG)

## Business Case
1. Key Partners
2. Key Activities
3. Key Resources
4. Value Proposition
    1. Increase quality & security, Reduce risk
        1. Reduce manual intervention and human mistakes
        2. Maintain stability while introducing change
    2. Increased automation frees people for more innovation work
        1. Increases team’s productivity; creates capacity
            1. Industry average: 10% of a team's time
            2. Our current team: 1 full time devops person, 2-5 days/month other team members time.
    3. Tighter alignment with the business
        1. Ability to deliver business value sooner and more frequently
        2. Ability to release on demand
    4. Supports agile practices and enables further maturation of Lean-Agile efforts
5. Customer Relationships
6. Channels
7. Customer Segments
8. Cost Structure
9. Revenue Streams

## Challenges:
1. Auditable approvals: A SOX-compliant application requires an auditable business approval prior to moving anything to production.
    1. Role-based approvals
    2. Audit trail of who approved and when
    3. One approval for many components. e.g. Everything in the user acceptance testing environment is "approved" based on 2 business approval
3. Auditable pipeline changes: Since approvals are role-based and managed by the pipeline, the audit group will need to see what rules were in place for a given production release and any rule changes that may occur over time.
4. Moving the latest "good" version of each component based on one timed/approval event.

## Proof Points
1. Audit Trail: Trace the origin of an item deployed to production
2. Audit Trail: who approved a stage and when
3. Audit Trail: what, if any, changes were made to a pipeline and when
4. Notifications: Support notification through email, message, custom application, and 3rd party applications 
5. Approvals: One approval for many deployable components
6. Approvals: Business friendly interface for notification and approval
7. Security: Role based access to view, trigger, and change pipelines
    1. Admins - all access
    2. Developers - Cant create/updates pipelines
    3. Business - Can only see "production" pipeline, can approve the "Business Approval" stage
    4. Auditors - Read only access to all pipelines
 
## Tool Contenders
1. Jenkins Pipelines | [Jenkins Installation](./Jenkins-Installation) | [Jenkins POC Results](./Jenkins-Results)
    1. Pros: 
        1. Great for moving one component from SCM through deployment with automated tests at each step along the way.
        2. Popular OSS tool with a large, active community.
        3. Pipeline as code - the CI-CD pipeline moves with the code it supports.
    2. Cons: 
        1. Weak support for manual approval steps
        2. Will require a lot of custom development to achieve the desired features
        3. Pipelines really feels like an after thought bolted onto the existing Jenkins CI model.
2. GoCD | [GoCD Installation](./GoCD-Installation) | [GoCD POC Results](./GoCD-Results)
    1. Pros: 
        1. The "fan-out" and "fan-in" concepts appear to allow for pushing multiple deploy-able components together, as needed. This interaction can be visualized in the value stream map.
    2. Cons: 
        1. Pipeline triggers appear to be limited to automated (polling for changes in "material"), manual, and timed. It is not clear how these would fit with the need to deploy based on a business approval.
3. Spinnaker | [Spinnaker Installation](./Spinnaker-Installation)
    1. Pros: 
        1. Treats cloud-based CD strategies as first class citizens (cluster mgmt, blue/green, rolling blue/green, canary, etc).
        2. Pub/sub and webhook triggers appear to support the approval scenarios.
        3. Web UI for creating pipelines, pipelines can be manually edited as JSON.
    2. Cons: 
        1. Custom development of approval components is required (e.g. notify of need for approval and approve).
4. Puppet Pipelines
    1. Pros: 
        1. Built-in support for RBAC and approval/workflow steps.
    2. Cons: 
        1. The free SAAS version has limited functionality so it's difficult to determine if it fits the need.

## Current State
![current state](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipelines/current-state.PNG)
## Target State
![target state](https://github.com/cinnojam/AdvanvcedCICDPipeline/blob/master/docs/pipelines/target-state.PNG)