# OnToGraPh Studio 操作指南

[产品图解](https://openontograph.org/zh/visual-studio/) · [English guide](https://github.com/sev7enITA/OntoGraph/wiki/Visual-Studio)

**0.3.0 新功能。** 在 **Semantic review** 中比较草稿、检查 SHACL 覆盖范围、查看迁移要求并暂存本地 RDF。[中文操作指南](Semantic-Release-Review) · [试用 Aurora 21](https://openontograph.org/zh/changelog/#aurora-21)。

## 启动截图所用版本

从 [GitHub 下载源码 ZIP](https://github.com/sev7enITA/OntoGraph/archive/19d495cb0a06f791b39faf2030ff62e837a23083.zip)，解压后进入包含 README.md 的目录。安装 Python 3.10 或更高版本后，执行以下命令，并打开终端显示的本地地址。

```sh
python3 -m ontograph studio
```

独立工作台在本机运行。私有门户需要另外登录。公开的回归案例可以直接在网站查看。

## 编辑流程和查看概念

进入 **Modeler**，根据已有步骤生成流程图，拖动活动节点并连接决策。浏览器保存布局，导出工作簿可在另一台电脑上继续。切换到 **Semantic Studio**，选择概念，在检查器中查看字段、定义和关系。

![合成订单语义图与属性检查器](https://openontograph.org/visual-studio/images/graph.webp)

## 查看 SQL 代理收到的术语

打开 **SQL glossary**，选择 **Synthetic orders release**。逐行输入 `invoices.status`、`invoices.gross_cents` 和 `invoices.tax_cents`。点击 **Preview glossary** 并查看 **Booked revenue**。删除税额列再预览，该术语将被排除。检查器显示原因，**Agent context (JSON)** 展示传给代理的内容。检查自己的注册表导出文件时，使用 **Pinned release** 并输入从审查记录独立取得的 SHA-256。

![合成订单版本、列范围和术语定义](https://openontograph.org/visual-studio/images/glossary.webp)

## 在草稿中预览映射

若要重现截图中的字段和概念，在源码目录运行以下命令。文件名必须尚未使用。

```sh
python3 -c "import json; from pathlib import Path; b=json.loads(Path('examples/sql_benchmark/studio-orders.release.json').read_text()); open('orders-studio-draft.json','x').write(json.dumps(b['payload']))"
python3 -m ontograph studio --model orders-studio-draft.json
```

在 **SQL glossary** 中输入上面的三列。在图中选择 **Semantics → Entire model**，将 `returns.status` 拖到 **Booked revenue**，或用 **Map SQL field** 和键盘选择两者。对话框会显示增加此依赖后，概念将超出当前列范围。按 Escape 放弃建议，选择 **Apply to draft** 将其加入本地草稿。正式发布需经过注册表审查。

![字段映射前后对比](https://openontograph.org/visual-studio/images/mapping.webp)

## 查看回归记录

在 **Regression evidence** 中选择问题，阅读观察记录、作者分类、后续完整测试结果和已记录的独立回放。原始 CSV 链接指向对应的数据行。[浏览 24 个公开案例](https://openontograph.org/zh/research/#regression-evidence)


使用**来源审查**比较观测工作簿和当前发布版本，暂存提案并查看证据变更。[在线试点、操作指南与案例截图](Source-Review-zh-Hans)。
