### CI/CD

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

  ┌─────────────────────────────────────────┐   ┌─────────────────────┐   ┌─────────────┐
  │    Automation, machine to machine       │   │ End users/Browsers  │   │    Agents   │
  │    command line prompt (curl, wget..)   │   │                     │   │             │
  └─────────▲─────────────────────▲─────────┘   └───────────▲─────────┘   └───────▲─────┘
            │                     │                         │                     │
            │                     │                         │                     │
            │                     │                         │                     │
┌───────────▼───────────┬─────────▼───────────┬─────────────▼───────────┬─────────▼──────┐
│   Command line CLI    │   HTTP Endpoints    │  Web user interface     │    Remoting    │
├───────┬───────────────│                     │                         │                │
│  SSH  │   websocket   │                     │  (Jelly /Groovy views)  │                │
│       │   or HTTP     │                     │                         │                │
│       ├───────────────┴─────────────────────┴─────────────────────────┤                │
│       │                                                               │                │
│       │       Stapler: security, routing, requests processing         │                │
│       │                                                               │                │
├───────┴───────────────────────────────────────────────────────────────┴────────────────┤
│                                                                                        │
│                       Business layer: models, processing, scheduling                   │
│                                                                                        │
├────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                        │
│                      Storage layer: XML files on JENKINS_HOME                          │
│                                                                                        │
└────────────────────────────────────────────────────────────────────────────────────────┘

#### Tell me about different strategies for deploying to a different environment   

There are many different approaches to branching, but we can set upping different branches in Code Version Control System with many triggers: create branch for QA, Testing group, DevOps, Developers and etc after triggering some action it will pull our code for example into Jenkins or Github Action, where we can manipulate them in future, deploy code to the necessary environment, run tests, and etc
