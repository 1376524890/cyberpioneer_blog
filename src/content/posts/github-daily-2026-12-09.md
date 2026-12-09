---
title: "GitHub 每日开源精选 · 2026-12-09｜说好的上线了，怎么还是旧版？"
published: 2026-12-09
draft: false
description: "PR 是绿的，页面却没变。沿着镜像、配置、集群三处查过去，看看 Harbor、Helm 和 Flux 各能帮上什么忙。"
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

晚上十点，群里刚发完「报名网站已上线」。有人点开链接，发回来一张截图：**怎么还是上次活动的报名表？**

换浏览器，还是旧的。PR 是绿的，部署群里还留着一句「镜像拉 latest 就行」。这时候多刷新几次，最大的作用大概是让大家都知道你在线。

假设问题不在浏览器缓存，往回查有三处：**集群有没有拿到新提交，部署配置有没有指向新镜像，镜像里装的是不是刚构建出来的版本。** 这期的三个项目，正好各能查一处。先从最容易被误会的 `latest` 说起。

## 01｜Harbor：两个镜像都叫 latest，你猜线上是哪一个？

前几天你推了一个 `signup:latest`，今天又推了一次。名字没变，背后已经不是同一份镜像。拿聊天记录来做追溯，就像拿「最新版.docx」去找上周的文件：大概知道是什么意思，但找不到那一份。

Harbor 是个能自己部署的镜像仓库。进 **Repositories**，点开报名网站的镜像仓库，除了标签，还有一串以 `sha256:` 开头的 **digest**。发布记录里留它，比写「晚上十点的 latest」管用：下回可以直接对比集群实际拉取的镜像。

![Harbor 仓库制品列表中的漏洞扫描状态](./images/github-daily-2026-12-09/harbor-artifact-status.png)

*Harbor 制品列表。右侧是扫描状态，不是上线状态。图片：[Harbor 官方文档](https://goharbor.io/docs/main/administration/vulnerability-scanning/scan-individual-artifact/)，© Harbor Authors，CC BY 4.0。*

这一页还有个挺容易看错的地方。接了扫描器以后，你可以选中一份镜像发起扫描。显示 `Queued` 是还在排队，`Not Scanned` 是根本没扫。别看它没亮红灯，就当检查已经过了。真扫完，点进那份制品的 digest，再看具体是哪个组件、什么版本、有没有能升的版本。

![Harbor 扫描完成后的结果展示](./images/github-daily-2026-12-09/harbor-scan-result.png)

*扫描完成后才能看结论。图片：[Harbor 官方文档](https://goharbor.io/docs/main/administration/vulnerability-scanning/scan-individual-artifact/)，© Harbor Authors，CC BY 4.0。*

[开源地址：goharbor/harbor](https://github.com/goharbor/harbor)

## 02｜Helm：配置写了三份副本，渲染出来呢？

再往下查，有人打开配置说：「我明明改过了。」确实，改的是一份 values 文件。至于部署用的是不是这份、模板有没有读到那一项，光看这行改动还真答不出来。

不必去测试集群碰运气。装了 Helm，就能先拿默认 Chart 试一次：关掉自动伸缩，把副本数改成 3，再让它吐出真正的 Kubernetes 清单。

```bash
helm create signup
printf 'replicaCount: 3\nautoscaling:\n  enabled: false\n' > signup-test.yaml
helm template signup ./signup -f signup-test.yaml > rendered.yaml
```

我用 Helm 4.0.0 跑了这个例子：输出里的 `Deployment` 确实是 `replicas: 3`。审你自己的项目时，更有用的是把改动前后的配置各渲染一遍，用 `diff -u` 比较。你以为只换了镜像，但如果端口也改了，它会和镜像一起出现在差异里。

`helm template` 不会把东西部署上去。渲染正确、集群也肯收，这是两次检查。至少现在出了问题，你知道该回头看模板，还是往集群那边查。

[开源地址：helm/helm](https://github.com/helm/helm) · [helm template 命令说明](https://docs.helm.sh/docs/helm/helm_template/)

## 03｜Flux：PR 合并了，不代表集群收到了

假如镜像和清单都对，最后去看集群。Flux 会自己从 Git 拿配置、应用变更，还会把它处理到了哪一步记下来。以后群里再有人问「上了吗」，可以回一个提交号，而不是回「应该上了」。

在已经装好 Flux 的测试集群里，先看两条：

```bash
flux get sources git -A
flux get kustomizations -A --show-source
```

第一条看 Git 来源有没有取到新提交，第二条看这份配置有没有应用成功。**新提交已经取到了，Kustomization 却不就绪**，就去读它的状态消息：可能是配置路径写错了，也可能是健康检查没过。再合一个空 PR 让它跑一次，对这两类问题都没什么用。

想找个小东西试手，就在测试环境把副本从 1 改到 2。合并以后，先看 Flux 记录的新修订，再查集群里的实际副本数。两边对得上，才算看到改动从 Git 走完了这一趟。

[开源地址：fluxcd/flux2](https://github.com/fluxcd/flux2) · [Flux 入门](https://fluxcd.io/flux/get-started/) · [Kustomization 状态说明](https://fluxcd.io/flux/components/kustomize/kustomizations/)
