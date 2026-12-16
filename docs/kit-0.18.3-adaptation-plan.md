# Kit 0.18.3 / scxmljs 0.6.0 适配计划

> 状态：**已实施并提交（`334ea4d`），已部署 HA 测试服务；待推送、打 tag 与发布**
> 宿主：`@changzhen976/node-red-contrib-statechart@0.11.0`
> 原依赖：`statechart-kit@0.17.0` + `@tinyactors/scxmljs@0.5.1`
> 当前依赖：`statechart-kit@0.18.3`（npm）+ `@tinyactors/scxmljs@0.6.0`
> 目标插件版本：`0.11.0`
> 预估工作量：**1–1.5 人日 + 追加监控页 help 约 0.25 人日**（不含全原生工具栏改造）

---

## 1. 结论

这是一次**依赖升级 + 宿主清理**，不是 creator 那种画布交互大改：

- `<scxml-view>` 的 element API 在 0.5.1/0.6.0 之间未变；
- Node-RED 监控页直接使用原生 `<scxml-view>`，已通过 `view.zoom` 接入原生缩放；
- 没有 creator 的详情页 `passive`、auto-height、`--scxml-max-scale` 问题；
- 全页编辑器由 kit `mountEditor` 承载，功能开关只是配置变更。

主要风险是布局视觉变化、浏览器回归和依赖不一致，不是 API 迁移。

## 2. 影响矩阵

| 范围 | 影响 | 处理 |
| --- | --- | --- |
| 全页编辑器 | kit 0.18.3 增加 `StateNode.description`、`nativeStateHelp`、`canvasEventForms`、0.6 观察事件 | 现有 feature flags 保留；建议打开 `nativeStateHelp` |
| 监控页 | 使用原生 `<scxml-view>` + 自定义 `view.zoom` 工具栏 | 保留自定义工具栏；不改 transform；删除旧 camera；追加启用 `?` help/description |
| `monitor/camera.mjs` | 运行时已不再引用，只剩测试和 esbuild 复制 | 删除文件、测试和复制项 |
| 运行时节点 | `SessionRunner` 事件为增量扩展；`serializeToDisplayScxml` 兼容 | 不需要改节点契约，跑现有测试 |
| 直接依赖 | 宿主直接依赖 `@tinyactors/scxmljs` | 必须同步升到 `0.6.0`，避免两套 view/layout |
| Kit 依赖 | 当前 vendored tarball | 改为 npm `statechart-kit@0.18.3`（构建期内联），移除旧 vendored tgz |
| 布局 | 0.6.0 标签/边位置、面积变化 | 重跑 monitor/editor 浏览器回归和窄侧栏 fit 检查 |
| KIT-002 | parallel 直接挂 history 仍可能崩 | 已接受的上游限制；不 fork，不做本轮修复 |

## 3. 功能设置决定

### 保留的编辑器开关

保持 `editor-page/main.ts` 当前设置：

- `toolbar` / `structure` / `canvas` / `properties`
- `canvasTransitionTooltip: true`
- `structuredActions` / `variables` / `events`
- `simulation` / `simBar` / `validation` / `importExport` / `undoRedo`
- `exit: true`
- `resizablePanes: true`
- `examples: false`（使用 Node-RED 自己的节点配置/保存流程）
- `deploy: false`（保存走 Node-RED 适配器）

### 新增

```ts
nativeStateHelp: true
```

理由：kit 0.18.2 起提供 `StateNode.description`，kit 的 `ChartCanvas` 会自动把描述传入
`view.descriptions`；Node-RED 编辑器不需要额外 API 就能显示官方 `?`。

注意：Node-RED 旧节点的 `doc` 可能没有 `description`，`?` 气泡会显示空的官方提示。
如需让用户看到内容，升级后可在机器文档中补描述；不阻塞功能升级。

### 保持关闭

```ts
canvasEventForms: false
```

理由：这是仿真态官方事件数据表单；Node-RED 已有自己的事件注入/编辑界面。保持默认关闭，
避免改变现有仿真点击语义。只有后续明确需要事件 payload 表单时再开启并补浏览器测试。

### 监控页

**建议保留现有自定义工具栏**：

- 机器选择、zoom −/100%/+/适应、Refresh、Edit 始终可见；
- 按钮映射 `view.zoom`，原生 pan/zoom 仍由 `<scxml-view>` 负责；
- 侧栏窄屏下比原生 hover 工具条更易用。

**保持不做**：

- 不在本轮把监控页切换成完全原生 zoom/fit 工具栏；

**追加启用 `?` help/description（2026-12-16 维护者要求）**：

- 新增 `GET /statechart/api/machines/:id/descriptions`，返回
  `stateDescriptions(doc)` 映射；
- 监控页加载时设置 `<scxml-view>.descriptions`，并移除隐藏
  `::part(help)` 的 CSS；legacy source 继续由状态前的 XML 注释提供描述。

### 清理

- 删除 `monitor/camera.mjs`；
- 删除 `test/camera.test.cjs`；
- 从 `esbuild.config.mjs` 的复制列表移除 `camera.mjs`；
- 同步更新 `docs/`、`CHANGELOG.md` 中关于旧 camera 的描述。

## 4. 工作分解

| ID | 任务 | 文件 | 估时 |
| --- | --- | --- | ---: |
| P0-1 | kit npm 版本 + scxmljs 版本、lock、插件版本 `0.11.0`、CHANGELOG/NOTICE/第三方许可 | `package.json`、`package-lock.json`、`CHANGELOG.md`、`NOTICE`、`THIRD_PARTY_LICENSES.md` | 0.25d |
| P0-2 | 编辑器开启 `nativeStateHelp: true`，补/跑 feature 开关验证 | `editor-page/main.ts`、浏览器/单测 | 0.25d |
| P0-3 | 删除旧 camera，调整 build 复制列表和测试 | `monitor/camera.mjs`、`test/camera.test.cjs`、`esbuild.config.mjs` | 0.25d |
| P0-4 | 单测、类型、Node 22.9、`check:kit`、`release:check` | `npm run verify:all` | 0.25d |
| P0-5 | Firefox 浏览器回归 + Node-RED 临时实例 live 套件；必要时修 selector/时序 | `test:browser`、`test:p4`、`test:e2e`、`test:live` | 0.25d |
| P0-6 | 更新 Node-RED 测试服务器插件并验证 monitor/editor | plugin 目录备份、重启、浏览器检查 | 0.25d |
| P1-1 | 追加监控页 help/description：描述 API、monitor 接入、解除 help 隐藏、测试 | `src/nodes/machine.ts`、`src/runtime/monitor.ts`、`monitor/monitor.js`、`monitor/monitor.css`、测试 | 追加约 0.25d |
| **合计** | **推荐范围 + 追加 help** | | **约 1.25–1.75d** |

## 5. 验证清单

### 代码与包

```bash
npm run typecheck
npm test
npm run check:kit
npm run release:check
npm run test:live
```

- Node 22.9 与当前 Node 均运行单测；
- `npm pack`/clean install 检查：`dist`、monitor 资源、`statechart-kit` 与 scxmljs 版本；
- 确认 `node_modules` 中只有一份 `@tinyactors/scxmljs@0.6.0`（`npm ls`）。

### 浏览器

- 全页编辑器：
  - 打开/关闭/保存；
  - `?` help 显示描述（若文档有 description）；
  - simulation、event 表单仍默认关闭；
  - tooltip、resizablePanes、undo/redo；
- 监控页：
  - 机器切换、refresh、变量面板；
  - 自定义 zoom ±、100%、适应；
  - 原生 Ctrl+滚轮 / 拖拽 pan；
  - 窄侧栏下画布 fit/滚动；
  - 编辑按钮 URL 和 token；
- 部署/运行时：
  - 新部署机器版本刷新；
  - running/stopped 状态和 active 高亮；
  - 无 console/page error。

### 测试服务器

1. 备份当前 Node-RED plugin 目录；
2. 替换为新 plugin tarball/构建；
3. 重启 Node-RED；
4. 验证 `/`、monitor iframe、全页编辑器、已有机器；
5. 保留旧 plugin 目录作为回滚点。

## 6. 风险与注意事项

| 风险 | 缓解 |
| --- | --- |
| kit 与宿主直接 scxmljs 版本不一致 | 同时升 `statechart-kit-0.18.3.tgz` 和 `@tinyactors/scxmljs@0.6.0`；检查依赖树 |
| 0.6 布局视觉变化导致窄侧栏 fit 变差 | 浏览器截图/尺寸检查；保留自定义 monitor zoom；必要时只调 monitor 容器高度，不改原生 transform |
| 浏览器测试依赖 Firefox/geckodriver | 用 `test:live`/`STATECHART_BROWSER=1`；不把仅本地依赖加入普通单元门禁 |
| 旧节点无 description，help 为空 | 可接受；需要内容时补 doc description；不阻塞升级 |
| KIT-002 | parallel 直接挂 history 仍可能崩溃；升级说明保留，不在本轮 fork |
| KIT-005 | 0.6 仍有已知共线基线；监控页需人工看真实图 |
| 旧 camera 清理影响测试/构建 | 同步删除测试和 esbuild 复制项；保持 monitor `view.zoom` API 不变 |
| 测试服务器插件缓存 | 停止/替换/重启并核对容器内版本；备份旧目录 |

## 7. 完成定义（DoD）

- [x] `package.json`/lock 为 `statechart-kit@0.18.3` + `@tinyactors/scxmljs@0.6.0`
- [x] 插件版本更新到 `0.11.0`，CHANGELOG/README/NOTICE 同步
- [x] 编辑器 `nativeStateHelp: true`，`canvasEventForms` 保持关闭
- [x] `monitor/camera.mjs`、测试和 build 复制项已移除
- [x] `typecheck`、单测、Node 22.9、`check:kit`、`release:check` 通过
- [x] 浏览器 smoke/P4/E2E/live 通过（Firefox + 临时/运行中 Node-RED）
- [x] Node-RED 测试服务器已验证，旧 plugin 有回滚备份
- [x] `docs` 本计划状态、CHANGELOG 与最终版本对应

### 实施记录（2026-12-16）

- kit 已从 npm 安装 `0.18.3`，不再使用 vendored tarball；`statechart-kit` 回到
  `devDependencies`，`check-kit.mjs` 期望版本同步为 `0.18.3`。
- 测试服务器 `homeassistant` 的 `nodered` 容器已更新到插件 `0.11.0`；
  旧插件完整备份在 `~/docker/nodered/plugins/node-red-contrib-statechart.prev-before-kit0.18.3-20261216`。
- 追加监控页 help/description 后重新部署；本次备份在
  `~/docker/nodered/plugins/node-red-contrib-statechart.prev-before-monitor-help-20261216`。
- 测试服务器 10 台状态机已补充描述文本（5 台 ProjectDoc 写
  `StateNode.description`，5 台 legacy source 写状态前 XML 注释）；
  flows 备份在 `~/docker/nodered/data/flows.json.bak-before-state-descriptions-20261216`。
- 验证：`verify:all`（含 Node 22.9）、`test:live`（smoke / P4 / E2E / cascade）、
  对运行中测试服务器的只读 `test:browser` 均通过；全页编辑器 `chart-host`
  不带 `help-hidden`，确认 `nativeStateHelp` 已开启。
- 监控页验证：`/descriptions` 返回 ProjectDoc 描述，`?` 按钮可见，点击后
  help popover 显示状态描述与转移；Traffic Light 的 XML 注释描述同样可见。
- 代码评审清理：`getStateDescriptions` 复用 `parseMachineDoc`，删除未使用的
  descriptions 响应 `version` 字段，并移除仓库中的旧 `statechart-kit-0.17.0.tgz`。
- 已提交 `334ea4d`；未执行推送、打 tag 与 npm 发布。

## 8. 不在本轮范围

- 监控页切换到完全原生 zoom/fit 工具栏；
- KIT-002 上游 fork/patch；
- Node-RED 生产发布（是否发布、发布时间由维护者决定）。
