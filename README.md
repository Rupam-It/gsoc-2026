GSoC 2026 final report by Rupam

project : https://summerofcode.withgoogle.com/programs/2026/projects/iGyBNWXX

mentors : Radostin Stoyanov, Adrian Reber, Prajwal Nadig

proposal: (will add later)



## introduction 


## overview: 

The Checkpoint-Restore Operator for Kubernetes provides mechanisms for managing container checkpoints and their retention, but it previously lacked support for automatically creating checkpoints based on user-defined policies. This project extends the operator by introducing policy-based automated checkpointing, enabling users to declaratively define conditions under which checkpoints should be created.

The project introduces a new CheckpointSchedule Custom Resource Definition (CRD) and a controller that supports multiple checkpoint triggers, including cron-based schedules, CPU and memory resource thresholds, Kubernetes cluster events such as node drain, pod eviction and preemption, and application-level signals through pod annotations. 



## work completed 
### implementation
### prs 



## challanges
## acknowledgements 
## future work
## resources