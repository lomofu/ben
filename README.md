**English** · [简体中文](README.zh-CN.md)

# Ben

Ben helps team leads publish shifts and announcements. Each team member can check their schedule on a personal dashboard.

![Personal dashboard](img/APP.-个人看板.png)

## How it works

- **Team management** — The account service handles identities and permissions. The company service manages teams, projects and messages.
- **Delivery** — Spring Boot services handle notification jobs and SMS. Koa services handle registration and email.
- **Web apps** — Two Vue applications separate the public site from the signed-in workspace.

![Service architecture](img/Ben微服务架构.png)

## Explore the project

Start in [code/Ben](code/Ben/). Check each service's configuration before connecting it to databases or messaging services. Use local secrets and test recipients.

The [Chinese guide](README.zh-CN.md) includes the complete screenshot gallery, service configuration examples and historical deployment notes for Rancher, Kubernetes, ConfigMaps and Istio. Review the original versions and replace all sample settings before deployment.

![Cloud deployment](img/Ben云原生应用架构.png)
