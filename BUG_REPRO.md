# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

磋商启动告知的期限算错了，比法定日期早一天，好几个案件被系统误判成超期。

```
$ ./ecoctl deadline show --id HJ-2026-001
{
  "claim_id": "HJ-2026-001",
  "filed_at": "2026-03-09",
  "filed_weekday": "Monday",
  "notice_workdays": 20,
  "notice_due": "2026-04-03",
  "notice_due_weekday": "Friday",
  ...
}
```

2026-03-09 是周一立案，按 20 个工作日往后数应该到 2026-04-06（周一），系统给的是 04-03（周五），整整差一个工作日。台账报表里的告知期限也跟着一起错。

README 里写明了工作日口径：跳过周六周日，**起始日本身不计入**，也就是立案当天不算第一个工作日。看起来是把立案当天算进去了。

另外注意一下立案日正好是周六或周日的情况，那种案件的期限目前看着是对的。自然日口径的鉴定期限、磋商期限、诉讼时效都没问题。

帮我修一下。已有测试跑一遍不要有回归。

## 含 Bug 版本

- 仓库：VanceMichael/go-annotation-13
- 仓库地址：https://github.com/VanceMichael/go-annotation-13.git
- parent SHA：fdfa0ae3a10f3a0ea5dcc17a1bb40341611cea1c

## 复现步骤

```bash
git clone -- https://github.com/VanceMichael/go-annotation-13.git bug-repro
cd bug-repro
git checkout --detach fdfa0ae3a10f3a0ea5dcc17a1bb40341611cea1c
go test ./internal/deadline/ ./internal/report/ -run "TestAddWorkdaysExcludesStartDay|TestAddWorkdaysFromWeekend|TestNoticeDueIsTwentyWorkdaysAfterFiling|TestNoticeDueAcrossFilingWeekdays|TestDocketNoticeDueUsesTwentyWorkdays" -count=1
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/deadline/ ./internal/report/ -run "TestAddWorkdaysExcludesStartDay|TestAddWorkdaysFromWeekend|TestNoticeDueIsTwentyWorkdaysAfterFiling|TestNoticeDueAcrossFilingWeekdays|TestDocketNoticeDueUsesTwentyWorkdays" -count=1
--- FAIL: TestAddWorkdaysExcludesStartDay (0.00s)
    deadline_test.go:50: AddWorkdays(2026-08-17, 1) = 2026-08-17, 期望 2026-08-18
    deadline_test.go:50: AddWorkdays(2026-08-17, 2) = 2026-08-18, 期望 2026-08-19
    deadline_test.go:50: AddWorkdays(2026-08-17, 3) = 2026-08-19, 期望 2026-08-20
    deadline_test.go:50: AddWorkdays(2026-08-17, 4) = 2026-08-20, 期望 2026-08-21
    deadline_test.go:50: AddWorkdays(2026-08-17, 5) = 2026-08-21, 期望 2026-08-24
    deadline_test.go:50: AddWorkdays(2026-08-17, 10) = 2026-08-28, 期望 2026-08-31
--- FAIL: TestNoticeDueIsTwentyWorkdaysAfterFiling (0.00s)
    deadline_test.go:95: 磋商启动告知期限 = 2026-09-11, 期望 2026-09-14
--- FAIL: TestNoticeDueAcrossFilingWeekdays (0.00s)
    deadline_test.go:118: 立案 2026-08-17 (Monday): 告知期限 = 2026-09-11, 期望 2026-09-14
    deadline_test.go:118: 立案 2026-08-18 (Tuesday): 告知期限 = 2026-09-14, 期望 2026-09-15
    deadline_test.go:118: 立案 2026-08-21 (Friday): 告知期限 = 2026-09-17, 期望 2026-09-18
FAIL
FAIL	ecoclaim/internal/deadline	0.033s
--- FAIL: TestDocketNoticeDueUsesTwentyWorkdays (0.00s)
    report_test.go:64: notice_due = 2026-04-03, 期望 2026-04-06
FAIL
FAIL	ecoclaim/internal/report	0.037s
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
$ go test ./internal/deadline/ ./internal/report/ -run "TestAddWorkdaysExcludesStartDay|TestAddWorkdaysFromWeekend|TestNoticeDueIsTwentyWorkdaysAfterFiling|TestNoticeDueAcrossFilingWeekdays|TestDocketNoticeDueUsesTwentyWorkdays" -count=1
--- FAIL: TestAddWorkdaysExcludesStartDay (0.00s)
    deadline_test.go:50: AddWorkdays(2026-08-17, 1) = 2026-08-17, 期望 2026-08-18
    deadline_test.go:50: AddWorkdays(2026-08-17, 2) = 2026-08-18, 期望 2026-08-19
    deadline_test.go:50: AddWorkdays(2026-08-17, 3) = 2026-08-19, 期望 2026-08-20
    deadline_test.go:50: AddWorkdays(2026-08-17, 4) = 2026-08-20, 期望 2026-08-21
    deadline_test.go:50: AddWorkdays(2026-08-17, 5) = 2026-08-21, 期望 2026-08-24
    deadline_test.go:50: AddWorkdays(2026-08-17, 10) = 2026-08-28, 期望 2026-08-31
--- FAIL: TestNoticeDueIsTwentyWorkdaysAfterFiling (0.00s)
    deadline_test.go:95: 磋商启动告知期限 = 2026-09-11, 期望 2026-09-14
--- FAIL: TestNoticeDueAcrossFilingWeekdays (0.00s)
    deadline_test.go:118: 立案 2026-08-17 (Monday): 告知期限 = 2026-09-11, 期望 2026-09-14
    deadline_test.go:118: 立案 2026-08-18 (Tuesday): 告知期限 = 2026-09-14, 期望 2026-09-15
    deadline_test.go:118: 立案 2026-08-21 (Friday): 告知期限 = 2026-09-17, 期望 2026-09-18
FAIL
FAIL	ecoclaim/internal/deadline	0.002s
--- FAIL: TestDocketNoticeDueUsesTwentyWorkdays (0.00s)
    report_test.go:64: notice_due = 2026-04-03, 期望 2026-04-06
FAIL
FAIL	ecoclaim/internal/report	0.002s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

定向测试与全量回归在 linux/amd64、linux/arm64 双架构下均通过。
起始日不计入工作日计数：2026-03-09 周一立案的告知期限为 2026-04-06 周一；2026-08-17 周一立案为 2026-09-14 周一。
立案日为周六或周日时结果保持正确；工作日区间统计不含起始日、含结束日。
期限当日不判定为超期，次日才判定为超期；自然日口径的其余时限不受影响。
