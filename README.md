# 📘 Math-Notebook (LaTeX Template)

一个面向 **数学笔记 / 课程讲义 / 自学记录** 的 LaTeX 模板，适合长期维护，并支持 **GitHub 版本管理 + 中文排版 + XeLaTeX/LuaLaTeX**。

本项目的目标是：

> **写数学时尽量少折腾格式，把精力集中在内容本身。**

---

## ✨ 特性一览

* ✅ **数学友好**：预定义 Def / Thm / Lem / Prop / Cor / Ex / Rmk 等环境
* ✅ **简写风格**：定理标题采用 `Def / Thm / Lem ...`，适合笔记
* ✅ **中文兼容**：基于 `ctex`，支持中文正文与标题
* ✅ **现代编译**：推荐 XeLaTeX 或 LuaLaTeX
* ✅ **结构清晰**：章节拆分，适合长期维护
* ✅ **VS Code 友好**：配合 LaTeX Workshop 使用

---

## 📂 项目结构

```text
Math-Notebook/
│
├── main.tex              % 主文件（只负责结构）
├── README.md             % 项目说明
│
├── chapters/             % 正文内容（按章节拆分）
│   ├── intro.tex         % 示例 / 说明章节
│   └── chapter1.tex
│
├── styles/               % 样式与宏定义
│   ├── packages.tex      % 宏包统一管理
│   ├── theorem.tex       % 定理环境定义（Def / Thm / ...）
│   └── commands.tex      % 自定义数学命令
│
├── figures/              % 图片资源
│
├── refs/                 % 参考文献
│   └── refs.bib
│
└── .gitignore
```

---

## 🧮 定理环境约定

本模板采用**简写显示名**，但保持语义清晰：

| 类型 | 环境名    | 显示效果 |
| -- | ------ | ---- |
| 定义 | `defn` | Def  |
| 定理 | `thm`  | Thm  |
| 引理 | `lem`  | Lem  |
| 命题 | `prop` | Prop |
| 推论 | `cor`  | Cor  |
| 例子 | `exmp` | Ex   |
| 备注 | `rmk`  | Rmk  |

### 示例

```tex
\begin{defn}
设 $f : \R \to \R$，若满足 $f(x+y)=f(x)+f(y)$，则称 $f$ 为可加函数。
\end{defn}
```

---

## 🔢 常用数学命令

在 `styles/commands.tex` 中已预定义常用命令，例如：

| 命令                   | 含义    |
| -------------------- | ----- |
| `\\R, \\C, \\N`      | 常见数集  |
| `\\E, \\Var`         | 期望与方差 |
| `\\argmax, \\argmin` | 极值算子  |

示例：

```tex
\[
  \hat{\theta} = \argmax_{\theta \in \R} \ell(\theta)
\]
```

---

## ⚙️ 编译方式

### 推荐方式（VS Code）

* 安装 **TeX Live 2025**（建议只保留一个版本）
* VS Code 插件：**LaTeX Workshop**
* 编译引擎：`XeLaTeX`

### 命令行

```bash
xelatex main.tex
```

如使用参考文献：

```bash
xelatex main.tex
bibtex main
xelatex main.tex
xelatex main.tex
```

---

## 🧠 使用建议

* **一章一个文件**（放在 `chapters/`）
* `main.tex` 只负责 `\\input{}`，不写正文
* 新命令 / 新环境统一放在 `styles/`
* 把模板本身当作“可阅读文档”来维护

---

## 📌 适用场景

* 📚 数学课程笔记（分析 / 代数 / 概率 / 泛函分析）
* ✍️ 自学笔记 / 长期知识整理
* 📄 小型讲义 / 讨论班 notes
* 🧑‍💻 GitHub 数学项目展示

---

## 🚀 后续可扩展方向（TODO）

* [ ] 定理环境加左边竖线 / 彩色框
* [ ] 定理索引（Index of Theorems）
* [ ] Proof 标题定制（Pf.）
* [ ] 多语言切换（中 / 英）

---

如果你正在用这个模板写数学，欢迎根据自己的习惯继续修改、扩展。

Happy TeXing!
