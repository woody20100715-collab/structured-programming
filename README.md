# 结构化编程 · Structured Programming

让 Codex 写出的代码能从入口一路读到结果。这个技能适用于新功能、脚本、修复和重构，沿用项目的语言习惯和现有接口。它只包含指令和显示配置，无需安装额外依赖。

[查看完整规则](structured-programming/SKILL.md) · [Codex 技能文档](https://developers.openai.com/codex/skills/)

## 安装到 Codex CLI 或 IDE

在 Codex 中发出这条安装请求。

> $skill-installer 请从 https://github.com/woody20100715-collab/structured-programming/tree/main/structured-programming 安装这个技能。

手动安装时，下载并解压仓库，或使用 Git 克隆仓库。在包含本文件的目录中运行以下命令，将技能安装到当前用户的技能目录。命令适用于 macOS、Linux 和 WSL，遇到同名技能会停止复制。

```sh
dest="$HOME/.agents/skills/structured-programming"
if [ -e "$dest" ] || [ -L "$dest" ]; then
  printf '已存在 %s，请先检查本地版本。\n' "$dest"
else
  mkdir -p "$HOME/.agents/skills" && cp -R structured-programming "$dest"
fi
```

也可以手动把整个 `structured-programming` 子目录复制到用户主目录的 `.agents/skills/` 下。若只希望在一个项目中使用，复制到该项目的 `.agents/skills/` 下即可。选一个位置，避免出现同名条目。

## 用一个重构任务试试

在 Codex 中输入 `/skills` 查看技能。它允许自动匹配。要确保某次任务使用这些规则，可以在提示中直接点名。

> $structured-programming 重构下面的 JavaScript 函数。保留输入顺序和重复项，跳过空记录，只返回启用用户的名字。请用空数组、混合输入和重复记录验证行为。

```js
function activeNames(users) {
  const names = [];
  for (const user of users) {
    if (user != null) {
      if (user.active) {
        names.push(user.name);
      }
    }
  }
  return names;
}
```

一种保留原有行为的写法是提前跳过无效记录，让正常路径少一层嵌套。

```js
function activeNames(users) {
  const names = [];
  for (const user of users) {
    if (user == null || !user.active) continue;
    names.push(user.name);
  }
  return names;
}
```

对这种小改动，一个函数就够了。遇到批量导入等复杂任务时，技能会引导 Codex 先确认失败时能否部分写入，再决定如何分开校验、转换和保存。交付前会检查关键分支、循环终止条件和错误路径，并说明实际运行了哪些测试。

## English

A Codex skill for writing and refactoring code with clear control flow. It uses top-down decomposition, keeps side effects visible, and checks boundary cases and observable behavior. The instructions are in Chinese.

Copy the inner `structured-programming` directory into `~/.agents/skills/` for personal use or `.agents/skills/` in a project. Mention `$structured-programming` in Codex to request it explicitly.

## License

[MIT](LICENSE)
