# ZiWeiDouShu / 紫微斗数

工作台仓库，只放索引与说明。三个子项目各自是独立的 git 仓库（各有远端、各自的历史），
内容不进本仓库，见 `.gitignore`。

| 目录 | 是什么 | 远端 | 许可 |
|---|---|---|---|
| `ziwei-doushu/` | Next.js 网站，倪海厦《天纪》体系，排盘引擎在 `lib/ziwei/`，含 AI 解读与合盘接口 | https://github.com/Renhuai123/ziwei-doushu | MIT |
| `ziwei-doushu-skill/` | AI Agent 技能包：排盘 CLI（iztro 双引擎对拍）、报告生成与审计脚本 | https://github.com/Seanding1998/ziwei-doushu-skill | 自定义：个人免费、商用付费 |

两者不是一套代码，也不是同一个作者。共同点只是都基于第三方库 iztro 起盘：

- 网站自己带引擎（真太阳时、夏令时、闰月四口径、亮度与流派开关都在 `lib/ziwei/`），
  不依赖技能包，也不调用它的 Python 脚本。
- 技能包可独立使用，输出的是 Markdown 报告；网站的 AI 接口走的是自己那份事实表。

所以谁也不是谁的上游：`clone` 哪个都能单独跑，两者只在「同一张盘两种引擎对不对得上」
这个层面对拍，以及「派别中立的那几条审计规则」上可以互相借。

## 本地怎么搭

```bash
git clone https://github.com/Renhuai123/ziwei-doushu.git
git clone https://github.com/Seanding1998/ziwei-doushu-skill.git
```

网站：`npm install` → `npm run dev`（排盘不需要任何 Key，AI 接口要配 `.env.local`）。
技能包：`pip install` 依赖后跑 `python scripts/ziwei.py`，详见它自己的 `SKILL.md`。
