# skills-three-little

3 个可直接安装到 Codex 的同事型 skills。

## 包含内容

- `colleague-d`
- `colleague-tyibsno`
- `colleague-xingfeng`

## 安装

```bash
git clone git@github.com:MOEA-LAB/skills-three-little.git
cd skills-three-little
mkdir -p ~/.codex/skills
cp -R colleague-d colleague-tyibsno colleague-xingfeng ~/.codex/skills/
```

如果你已经在仓库目录里，也可以直接执行最后两行。

## 使用

启动 `codex` 后，直接通过 skill 名调用：

```text
$colleague-d 真寄了
$colleague-tyibsno 帮我把这个实验先跑通
$colleague-xingfeng 看下这个 C++ 报错
```

## 目录结构

每个 skill 目录包含：

- `SKILL.md`：skill 主定义
- `.dot-skill-install.json`：安装元信息
