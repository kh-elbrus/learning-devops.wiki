```
Note: These are questions I faced during the interview process!
```

#### Can you explain the architecture of Jenkins? 

The architecture of Jenkins is divided into a few components: 

- End users/Browsers
- Agents
- Command-line CLI
- Web user interface 
- HTTP endpoints 
- Remoting 
- Stapler: security, routing, requests processing 
- Business layer: models, processing, scheduling 
- Storage layer: XML files on JENKINS_HOME  

Architecture diagram 

![image](https://user-images.githubusercontent.com/32587640/176131168-1b19599a-7b4b-4875-987d-6754c0d1a74e.png)

#### Tell me about different strategies for deploying to a different environment   

There are many different approaches to branching, but we can set upping different branches in Code Version Control System with many triggers: create branch for QA, Testing group, DevOps, Developers and etc after triggering some action it will pull our code for example into Jenkins or Github Action, where we can manipulate them in future, deploy code to the necessary environment, run tests, and etc
