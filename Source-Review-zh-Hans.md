# 在工作室审查来源

## 登录在线工作室

使用已获试点权限的账户登录，在 [Aurora 21](https://openontograph.org/OntoGraph/decisions/?lang=zh-Hans&workspace=source-aurora-21#source-review) 或[私人图书馆](https://openontograph.org/OntoGraph/decisions/?lang=zh-Hans&workspace=journey-personal-library#source-review)中打开**来源审查**。查看者可以比较来源和阅读提案，编辑者可以暂存变更、修订提案和创建候选版本，指定审查员可以批准或提出异议。激活仍遵循现有的发布流程。

将注册中心的当前发布版本与观测到的 OnToGraPh 工作簿或发布 JSON 比较。使用 `python3 -m ontograph studio --registry REGISTRY.sqlite` 启动工作室，打开 `/governance` 中的**来源审查**。输入角色令牌，选择观测文件或比较工作室草稿。结果会显示基准的激活编号和发布摘要。

- **比较来源。** 按模型标识对齐定义、别名和关系，找出可能受影响的流程、控制项和应用。仅修改发布日期不会生成提案。
- **暂存提案。** 作者保存来源引用和观测草稿。修订产生关联到原提案的新草稿。审查员可拒绝提案并记录理由。作者可以指定审查员和批准人数，把草稿提交为候选版本。当前的 SHACL 和 CI 要求继续适用。
- **审查证据。** 工作室并排展示旧证据和观测证据，标明关联规则、节点以及依据失效的裁定。只改变观测时间的情况会单独标注。结果使用上传的来源模型。

**Aurora 21** 案例比较建筑定义，追踪修订提案和候选版本。**私人图书馆**案例比较借阅交接证据，其中定义保持一致。

[带有工作室截图的示例](https://openontograph.org/zh/source-review/) · [角色与 API 参数](Source-Review)

## 在线工作室截图

截图直接取自登录后的在线工作室，使用合成试点账户，展示两个案例中查看者、编辑者和指定审查员能使用的操作。截图界面为英语。

### Aurora 21

**查看者** · 对比工作簿后，可以看到新增的技术档案要求，以及可能受影响的流程、控制项和应用。

![工作室并排显示获批的建筑定义和新来源中的定义。](https://openontograph.org/source-review/images/online/aurora-viewer.webp)

**编辑者** · 修订草稿保留原提案的链接。编辑者指定审查员、设置所需批准数，并可创建候选版本。

![Aurora 21 修订提案显示审查员、所需批准数和创建候选版本按钮。](https://openontograph.org/source-review/images/online/aurora-editor.webp)

**指定审查员** · 工作室显示候选版本已获批准，也提供提出异议的操作。获批发布版本继续生效。

![Aurora 21 候选版本显示批准记录以及批准和提出异议按钮。](https://openontograph.org/source-review/images/online/aurora-reviewer.webp)

### 私人图书馆

**查看者** · 交接记录增加了工作人员的核对信息。工作室显示变更前后的证据和关联借阅规则，定义保持一致。

![工作室并排比较两份交接证据，并列出 lend-copy 借阅规则。](https://openontograph.org/source-review/images/online/library-viewer.webp)

**编辑者** · 编辑者暂存证据修订，保留原草稿链接，并可创建候选版本供审查。

![私人图书馆修订提案显示原提案链接、审查员和候选版本操作。](https://openontograph.org/source-review/images/online/library-editor.webp)

**指定审查员** · 审查员批准证据修订。当前基准继续生效，借阅定义保持一致。

![私人图书馆候选版本显示批准记录以及两项审查操作。](https://openontograph.org/source-review/images/online/library-reviewer.webp)
