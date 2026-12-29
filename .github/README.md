# 据引 · 带引用的文档问答

在浏览器中打开一份文档，问一个问题，再点开答案旁的引用回到原文。据引只检索当前文档，依据不够时会说明缺少什么信息。

[查看演示源码](https://github.com/qhe85266-cyber/local-rag-citations/tree/346f8b5842c778d22d53def3d3c4b533e3fe8f02) · [下载源码 ZIP](https://github.com/qhe85266-cyber/local-rag-citations/archive/346f8b5842c778d22d53def3d3c4b533e3fe8f02.zip) · [操作说明](https://github.com/qhe85266-cyber/local-rag-citations/blob/346f8b5842c778d22d53def3d3c4b533e3fe8f02/使用说明书.md) · [开发记录](https://github.com/qhe85266-cyber/local-rag-citations/pull/1)

![据引检索退款规则并列出原文、引用和匹配依据](preview.png)

## 试一遍

1. 点「问退款」，查看答案旁的引用编号。点开编号，核对左侧文档的退款条款。
2. 点「问收购」。文档没有给出收购计划，页面会拒答，并解释问题里的哪些词缺少依据。
3. 切换到客服备忘，再问月费。第一份文档里的价格不应出现在这次回答中。

两份示例文档均为虚构材料。也可以上传自己的 `.txt` 或 `.md` 文件，内容只保留在当前页面。问答使用本地检索与摘录，不连接大模型。

## 本地运行

使用 Node.js 22.16 或更高版本。上面的源码链接指向已验证的演示版本 `346f8b5`。下载后解压，进入含有 `package.json` 的目录，运行以下命令。

```sh
npm ci
npm run dev
```

打开终端显示的本地地址。运行 `npm run check` 可复查分块、引用、拒答和切换文档后的检索范围。

用 Git 获取同一版本时，可执行以下命令。

```sh
git clone https://github.com/qhe85266-cyber/local-rag-citations.git
cd local-rag-citations
git switch --detach 346f8b5842c778d22d53def3d3c4b533e3fe8f02
```

项目使用 React、TypeScript 和 Vite 构建。许可见 [MIT](https://github.com/qhe85266-cyber/local-rag-citations/blob/346f8b5842c778d22d53def3d3c4b533e3fe8f02/LICENSE)。
