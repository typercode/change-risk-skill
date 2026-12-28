# 使用方式

在上线前评估 Java / Spring Boot 服务时，提供版本范围和线上生效配置。skill 会先验证版本、分诊影响域，再输出 `BLOCK / CONDITIONAL GO / GO`。

## 推荐提示词

```markdown
请使用 change-risk-checklist 对本次 Java/Spring Boot 服务变更做生产发布风险评估。

project=<项目或模块路径>
base_ref=<当前线上分支、tag 或 commit>
target_ref=<待发布分支、tag 或 commit>
production_config=<线上 profile、配置文件、渲染产物或配置中心导出>
deployment_context=<实例数/HPA、CPU/内存/JVM、DB/Redis/HTTP 限额、网络、监控、发布方式>

请按 V2 流程执行：

1. 验证 base_ref 和 target_ref，默认使用两点 diff；说明未提交改动、子模块、生成代码和构建产物是否纳入。
2. 生成变更概要和影响域清单，再深入命中的专项检查。
3. 展开线上最终生效配置及覆盖来源，不要只扫描单个 properties 文件。
4. 追踪调用方、Spring Bean 装配、profile、配置引用、定时任务、消费者、线程池和外部客户端。
5. 每项记录影响类型、结果、严重程度、证据、影响、建议动作和责任方/确认方。
6. 最终输出 BLOCK、CONDITIONAL GO 或 GO；关键门禁待确认时不能输出 GO。

固定门禁：

- 最终生效配置和环境隔离
- 安全、鉴权、凭据和敏感日志
- 数据、代码和配置回滚或前滚路径
- 监控指标、成功率语义、平台告警和发布后验证
- 实例数 × 连接池/线程池上限、超时、重试和服务端容量
- 日志落盘副本数与磁盘容量：`root` 是否同时挂文件 appender 和 STDOUT，启动脚本是否又把 stdout 重定向到同目录文件
- 产物内占位符残留：构建期替换（Maven `<filtering>`、`@...@`）被移除或改变时，审计 `src/main/resources` 下所有非 `application-*` 文件，确认每个占位符都有明确解析方（Spring / Logback / MyBatis / 原生 `Properties` / 第三方 SDK 约定读取）

日志配置属阻断级专查项：同一行日志被文件 appender 和启动脚本 `> console.log 2>&1` 重复全量落盘，且重定向副本没有滚动和上限时，直接判为阻断，不能因为配置了 `maxHistory` / `totalSizeCap` 就放行。

如果涉及数据库，请检查 expand/migrate/contract、DDL 锁表、索引成本、数据回填幂等性和新旧版本并行兼容。如果涉及锁，请检查本地锁的临界区和运行时竞争证据，以及分布式锁的 owner token、lease、续期、幂等和 fencing。

报告中禁止输出完整密码、token、AK/SK、私钥、Security Key、Jasypt 密文或可逆连接串，只能输出配置键和脱敏片段。
```

## 最小输入

版本模式至少需要：

- `base_ref`
- `target_ref`

生产配置或部署信息缺失时仍可评估代码差异，但对应门禁必须标记为 `⚠️ 待确认`，最终通常只能给出 `CONDITIONAL GO` 或 `BLOCK`。

如果只提供变更文件，skill 会进入文件模式，并明确说明未完成版本级影响分析。

## 输出摘要示例

```text
开始时间：2026-12-28 17:02:04 +0800
结束时间：2026-12-28 17:05:18 +0800
使用的 Agent：Antigravity
AI 模型：Gemini Helium (Low)

结论：CONDITIONAL GO
依据：未发现已确认阻断项，但数据库回填窗口和生产告警尚无平台证据。

放行条件：
- DBA 确认 DDL/回填耗时和中断恢复方案，发布前完成。
- SRE 提供新增接口的告警截图或导出配置，发布前完成。
```
