# Lexicon: DevOps, cloud, and reliability

Seed vocabulary. Prefer the concept first, then the provider's product name.

## Shipping

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| tests run every time I push | continuous integration (CI) | |
| always ready to release, or releases by itself | continuous delivery, continuous deployment | delivery keeps a human trigger |
| try the new version on a few users | canary release | |
| two copies, switch between them | blue-green deployment | fast rollback, double capacity |
| replace servers a few at a time | rolling deployment | |
| code is live but turned off | feature flag, dark launch | separates deploy from release |
| go back to the old version | rollback | data changes may not roll back |
| a site for every pull request | preview environment, ephemeral environment | |
| Git decides what runs | GitOps | an agent reconciles to the repository |
| build once, run it everywhere | immutable artifact, artifact promotion | |

## Infrastructure

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| servers written as code | infrastructure as code (IaC) | |
| someone changed it by hand | configuration drift | |
| replace servers, never fix them | immutable infrastructure | |
| adds servers when busy | autoscaling, horizontal scaling | vertical is a bigger machine |
| pay only when it runs | serverless, scale to zero | |
| first request is slow | cold start | |
| spreads traffic across servers | load balancer | |
| files served near the user | content delivery network (CDN), edge | |
| one door in front of all services | API gateway, reverse proxy | |
| hide the database from the internet | private subnet | |
| private servers can reach out, nobody reaches in | NAT gateway | |
| run and heal many containers | container orchestration | Kubernetes is one |
| extra helper beside each app | sidecar | |

## Staying up

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| survives a data center going down | high availability, multi-AZ | not disaster recovery |
| survives a whole region going down | disaster recovery, multi-region | |
| how much data can we lose | recovery point objective (RPO) | |
| how long can we be down | recovery time objective (RTO) | |
| promise of 99.9% | SLO, SLA | SLO is the internal target; SLA is the contract; SLI is the measurement |
| how much failure we can still afford | error budget | |
| stop calling a service that keeps failing | circuit breaker | |
| wait longer between tries | exponential backoff with jitter | |
| one failure must not take the rest | bulkhead, blast radius | |
| still works, just less | graceful degradation | |
| break it on purpose to learn | chaos engineering | |
| backup we can go back to any minute | point-in-time recovery | |

## Seeing and securing

| When they say | The word | Meaning, and what it is not |
| --- | --- | --- |
| know why it is slow or broken | observability | monitoring checks known questions |
| follow one request through everything | distributed tracing | |
| how slow for the unlucky users | tail latency, p95, p99 | the average hides it |
| too many alerts, nobody looks | alert fatigue | |
| steps to follow at 3 a.m. | runbook | |
| only the access it needs | least privilege | |
| no passwords in the code | secrets management | |
| pipeline logs in without stored keys | OIDC federation, workload identity | |
| block bad web traffic | web application firewall (WAF) | |
| flood of fake traffic | DDoS; rate limiting is one control | |
| where the cloud money goes | cost allocation, tagging, FinOps | |
