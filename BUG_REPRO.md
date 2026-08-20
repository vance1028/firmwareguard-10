# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

灰度波次已有一台设备明确失败，健康数又刚好达到最低值，发布平台仍批准了全量扩散。请修复推进逻辑，任何 canary 失败都应阻断 promotion。失败样本测试代码保持原貌，业务实现的改正不能来自跳过该分支或弱化“仍为 running”的断言。

## 含 Bug 版本

- 仓库：vance1028/firmwareguard-10
- 仓库地址：https://github.com/vance1028/firmwareguard-10.git
- parent SHA：e2dde099b3d5d59e49a97be02c803ac9c78dd96f

## 复现步骤

```bash
git clone -- https://github.com/vance1028/firmwareguard-10.git bug-repro
cd bug-repro
git checkout --detach e2dde099b3d5d59e49a97be02c803ac9c78dd96f
go test ./internal/service -run ^TestPromotionRejectsFailedCanary$ -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestPromotionRejectsFailedCanary$ -count=1
--- FAIL: TestPromotionRejectsFailedCanary (0.00s)
    firmware_control_contract_test.go:152: promotion err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.003s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/service -run ^TestPromotionRejectsFailedCanary$ -count=1
--- FAIL: TestPromotionRejectsFailedCanary (0.00s)
    firmware_control_contract_test.go:152: promotion err=<nil>
FAIL
FAIL	firmware-rollout-control/internal/service	0.140s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

验收时需要看到：推进逻辑，任何 canary 失败都应阻断 promotion；失败样本测试代码保持原貌，业务实现的改正不能来自跳过该分支或弱化“仍为 running”的断言。用于锁定该场景的 TestPromotionRejectsFailedCanary 必须从 main 的失败转为 post_fix 的通过，同时 ./internal/service 的既有成功场景不能被破坏；不能靠跳过用例或削弱检查获得绿色结果。
