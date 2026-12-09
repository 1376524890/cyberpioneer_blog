---
title: "镜像放哪儿、配置怎么改、上线后谁来盯？这三个开源工具可以一起用"
published: 2026-12-09
draft: false
description: "用 Harbor 查镜像、用 Helm 在本地预览部署配置、用 Flux 核对集群正在运行哪个提交。三个工具各有一个可以照着试的入口。"
tags: [GitHub, 开源, Kubernetes, 运维部署]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 41
githubRepos:
  - {name: goharbor/harbor, id: 50613991}
  - {name: helm/helm, id: 43723161}
  - {name: fluxcd/flux2, id: 258469100}
---

一个社团报名网站，本地跑通以后，接下来要交给别人部署。接手的人通常会问三句：镜像去哪里拉？测试环境的配置和正式环境差在哪儿？我刚合进去的改动，到底上没上？

这期看三个正好能回答这些问题的工具。各挑一个具体用法，不用先把整套 Kubernetes 平台搭起来才看得懂。

## 01｜Harbor：别只在群里丢一个镜像名

比如你在群里说「拉一下 `signup:latest`」。半个月后有人问线上到底用的哪个版本，群消息只能证明当时打了一个标签。标签可以重新指向别的镜像，**digest 才对应那份具体的内容**。

Harbor 是可以自己部署的镜像仓库。像报名网站这种内部项目，可以先建一个私有项目，让构建任务把镜像推进去。以后在项目的 **Repositories** 里点进对应仓库，就能看到每份制品的标签和 digest。测试通过后，发布记录里把 digest 一并存下来。出问题时，拿这条记录就能回去找实际用过的镜像，不用猜当时的 `latest` 指的是谁。

![Harbor 仓库制品列表中的漏洞扫描状态](./images/github-daily-2026-12-09/harbor-artifact-status.png)

*Harbor 官方文档截图。右侧 Vulnerabilities 一栏是扫描状态，不是部署状态。来源：[Scan Individual Artifacts](https://goharbor.io/docs/main/administration/vulnerability-scanning/scan-individual-artifact/)，© Harbor Authors，CC BY 4.0。*

如果实例接了扫描器，还可以选中一份镜像手动扫。这里容易看错：`Not Scanned` 是还没扫，`Queued` 是在排队。这两种都不能理解成「没发现问题」。扫描完成后，点 digest 可以看明细；排查时先看依赖版本和有没有修复版本，再决定是重建镜像还是记录例外。

![Harbor 扫描完成后的结果展示](./images/github-daily-2026-12-09/harbor-scan-result.png)

*Harbor 官方文档里的扫描结果示例。来源：[Scan Individual Artifacts](https://goharbor.io/docs/main/administration/vulnerability-scanning/scan-individual-artifact/)，© Harbor Authors，CC BY 4.0。*

[开源地址：goharbor/harbor](https://github.com/goharbor/harbor)

## 02｜Helm：改一行配置，先看看它会生成什么

还是这个报名网站。测试环境只想跑一个副本，正式环境想跑三个。如果直接复制两套 Kubernetes YAML，以后换镜像或者改端口，就得记得两边都改。Helm 的做法是把公共的资源写成模板，再用不同的 values 文件填入不同的值。

有 Helm 就能先试一遍，不需要连集群。下面拿默认模板做例子，故意关掉自动伸缩，把副本改成三个：

```bash
helm create signup
printf 'replicaCount: 3\nautoscaling:\n  enabled: false\n' > signup-test.yaml
helm template signup ./signup -f signup-test.yaml > rendered.yaml
```

打开 `rendered.yaml`，找到 `kind: Deployment`，往下看 `spec.replicas` 是不是 3。也可以把 `signup-test.yaml` 换成另一份配置，分别渲染后用 `diff -u` 对比。日常审 PR 时，我会先看生成出来的镜像地址、端口和副本数。单看 values 文件多少有点像看型录，渲染以后才知道模板是不是真的用了那个字段。

这里的 `helm template` 只是生成清单，不是发布成功。比如集群里缺某种自定义资源，单靠本地渲染并不能知道部署时会不会被拦。第一次接手别人写的 Chart，先渲染一遍再碰集群，至少能把「配置写错了」和「集群不接受」分开查。

[开源地址：helm/helm](https://github.com/helm/helm) · [helm template 命令说明](https://docs.helm.sh/docs/helm/helm_template/)

## 03｜Flux：PR 合了，集群跟上了吗？

有人把报名网站的新镜像配置合进仓库，群里却还是会问「这版上了吗」。Flux 的工作是让集群自己取 Git 里的配置、应用变更，并把结果记在状态里。平时改的是仓库，出了问题也能先查集群到底拿到了哪个提交。

如果测试集群里已经装了 Flux，先看两个对象就够：

```bash
flux get sources git -A
flux get kustomizations -A --show-source
```

第一条看 Git 来源有没有取到预期提交。第二条看对应的 Kustomization 有没有把配置应用成功。比方说来源已经更新，第二条却不显示就绪，那就不是「还没拉到代码」：点开状态消息查路径、缺少的配置对象或健康检查，比反复合 PR 更有效。

先用一个不重要的测试应用练一遍：提交一个能看出来的改动，比如把副本从 1 改到 2，等 Flux 报出新修订，再到集群看实际副本数。这几步能对上，再考虑把正式环境也交给它。以后遇到临时手改又被恢复，先回仓库看看：Flux 正在照着 Git 持续对齐状态，不是在跟你抢键盘。

[开源地址：fluxcd/flux2](https://github.com/fluxcd/flux2) · [Flux 入门](https://fluxcd.io/flux/get-started/) · [Kustomization 状态说明](https://fluxcd.io/flux/components/kustomize/kustomizations/)
