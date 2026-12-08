# Java SDK 版本更新

将 `light-oss-java-sdk` 更新至 `{目标版本}`。先由本次任务明确目标版本，再修改版本引用。

## 确认范围

- 在 SDK 根目录检查 `git status --short`、`git log` 和 `git tag --list`。保留工作区已有修改，核对 `pom.xml` 的当前版本和最近一次版本更新的提交或标签。
- 沿用 `主版本.次版本.修订号` 格式和项目既有版本序列，例如 `0.1.0`、`0.2.0`、`0.3.0`。保留历史版本号和标签。

## 同步版本和文档

| 文件 | 更新内容 |
| --- | --- |
| `pom.xml` | 项目自身的 SDK 版本。 |
| `README.md`、`README.zh-CN.md` | 当前版本和依赖示例。按实际变化同步兼容性说明、功能文档和必要的使用示例，保持中英文含义一致。 |
| `docs/maven-central-publishing.zh-CN.md` | 当前发布坐标和版本示例。 |
| `src/main/java/com/onlikee/lightoss/internal/ClientContext.java` | `User-Agent` 中的 `light-oss-sdk/{目标版本}`。 |
| `CHANGELOG.md` | 按版本倒序新增 `{目标版本}` 条目。 |

用 `rg` 搜索当前版本号和 `light-oss-sdk`，核对仓库内其他指向当前 SDK 版本的位置。精确更新这些引用，避免改动依赖版本、插件版本、XML Schema 地址和历史示例。兼容性说明中的版本范围按实际约定判断。

对照上一版之后的提交和实际代码整理 `CHANGELOG.md`，写清调用方能感知的变化。保留已有历史条目，证据明确的遗漏可补在对应版本，同一变更只归入一次。无法确认的历史归属或发布日期在交付说明中列为待核实。

## 验证与交付

保持现有文本文件的编码和换行符。新建或重写的文件使用 UTF-8 无 BOM。只修改本次版本更新所需内容。

在 SDK 根目录运行：

```powershell
mvn.cmd -B test
mvn.cmd -B package
git diff --check
```

检查完整差异和工作区状态，确认版本引用一致，报告修改文件、测试与构建结果、跳过项，以及 `target/` 中本次生成的主 JAR 文件名。

暂存、提交、推送和 Maven Central 发布均需明确授权。发布步骤见 [Maven Central 发布指南](docs/maven-central-publishing.zh-CN.md)。
