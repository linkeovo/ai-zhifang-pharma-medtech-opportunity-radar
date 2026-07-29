# Ruifu Skills

瑞孚自行开发的 Codex Skills 集合。每个 Skill 均保存在 `skills/<skill-name>/` 目录下，并以 `SKILL.md` 作为入口文件。

## Skills

| Skill | 版本 | 目录 | 用途 |
|---|---:|---|---|
| AI智访医药与医疗器械高管商机雷达 | 1.0 | `skills/ai-zhifang-pharma-medtech-opportunity-radar` | 企业调研、决策链、痛点证据、合作适配与会谈策略 |
| AI智访医药与医疗器械高管履历与合作切入雷达 | 2.0 | `skills/ai-zhifang-pharma-medtech-executive-profile-radar` | 高管身份核验、履历重建、职责分析与会谈假设 |

## 安装单个 Skill 到 Codex

以安装 v2.0 高管履历雷达为例：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo linkeovo/Ruifu-skills \
  --path skills/ai-zhifang-pharma-medtech-executive-profile-radar
```

安装 v1.0 企业商机雷达：

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo linkeovo/Ruifu-skills \
  --path skills/ai-zhifang-pharma-medtech-opportunity-radar
```

如果本地已经存在同名 Skill，安装器会停止以避免覆盖。请先备份或删除旧目录，再重新安装。

## 只用 Git 拉取一个 Skill

Git 本身不支持直接克隆单个子目录，可以使用 sparse checkout：

```bash
git clone --filter=blob:none --no-checkout https://github.com/linkeovo/Ruifu-skills.git
cd Ruifu-skills
git sparse-checkout init --cone
git sparse-checkout set skills/ai-zhifang-pharma-medtech-executive-profile-radar
git checkout main
```

把 `git sparse-checkout set` 后面的路径换成其他 Skill 目录，即可只拉取对应 Skill。

