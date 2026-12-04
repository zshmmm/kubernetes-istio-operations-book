# 第 1 章：API 错误预算回放

本实验在本地执行，不需要 Kubernetes、Prometheus 服务端或 Grafana。需要 PATH 中有 `promtool`，已验证版本为 3.5.0，可从 [Prometheus 官方发布页](https://github.com/prometheus/prometheus/releases/tag/v3.5.0)下载对应平台的归档获取。

在仓库根目录运行：

```bash
promtool check rules --lint=none examples/ch01/apiserver-rules.yaml
promtool test rules examples/ch01/apiserver-test.yaml
```

规则检查应报告 21 条规则，测试应输出 `SUCCESS`。这些是 Prometheus 规则与测试输入，不是 Kubernetes 工作负载清单，无需 `kubectl apply`。

## 规则来源与范围

`apiserver-rules.yaml` 包含完整的 30 天可用性记录、`1h` 和 `5m` 的读写消耗率记录，以及最快档预算告警。实验目标为 30 天可用性 99%。第三方代码的来源、版权与许可保留在规则文件头及随附的 LICENSE、NOTICE 文件中。

可用性组每 3 分钟求值；其余组在本测试中每分钟求值。测试明确列出组求值顺序。

配套规则中的 `code_verb:apiserver_request_total:increase1h` 按互斥的 `2..`、`3..`、`4..`、`5..` 选择器定义四条同名记录。promtool 的重复规则 lint 会报告它们，因此检查时使用 `--lint=none`；PromQL 和规则文件语法检查仍执行。该文件是教学用子集，不包含其他预算档位，不应替换生产环境的完整规则集。

## 样本与验收

每分钟采样一次，时间从 0 开始：

- 0～60 分钟：全部请求耗时 0.2 秒。
- 61～90 分钟：PATCH 每分钟 600 次，其中 300 次耗时 2.4 秒，另外 300 次仍为 0.2 秒。
- 91～150 分钟：PATCH 恢复正常。
- 三类读取分别为 GET/resource、LIST/namespace、LIST/cluster，各每分钟 200 次，全程正常。
- 所有请求返回 200；每类均显式提供始终为零的 500 计数器。

每类保留 [Kubernetes v1.30 SLI 指标](https://github.com/kubernetes/kubernetes/blob/v1.30.0/staging/src/k8s.io/apiserver/pkg/endpoints/metrics/metrics.go)全部 21 个有限桶、`+Inf`、count 和 sum。桶使用累计计数，`+Inf` 等于 count；没有通过删除序列制造故障。

测试逐分钟断言第 60～99 分钟的告警状态：79～92 分钟 firing，其余时间不触发。另断言正常基线可用性为 1、慢写时写入短窗口未达标比例为 0.5、读取不受影响、5xx 始终为零、恢复后短窗口归零而长周期仍有消耗。

这些断言覆盖规则触发与解除，不验证 Alertmanager 消息送达。150 分钟样本也不构成完整 30 天的 SLO 报表。
