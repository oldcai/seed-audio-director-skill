[English](README.md) | 简体中文

# seed-audio-director-skill

让 agent 把你想要的声音写成一份**声音分镜**：一段字节 **Seed Audio 1.5** 在即梦网页版里能照着做的提示词。要逐句管情绪时，它改写成带行内标签的 **SeedTTS 3.0** 台词。每次都附一张操作卡（走哪个模式、传什么、勾什么）、积分估算和验收清单。

方法和实测数据出自 huangserva（[@servasyy_ai](https://x.com/servasyy_ai)）的长文《Seed Audio 1.5满足了我所有对声音的梦想：配齐影视、口播、数字人、游戏和有声书的声音，保姆级完全文档》，原帖：

https://x.com/servasyy_ai/status/2127949818421223855

本仓库是对这篇公开文章方法的独立整理和重写，不是原文的翻译或转载，和原作者、和字节跳动都没有关联。

配套讲解视频，系列「Seed Audio 1.5」共 2 节课（播放列表：https://www.youtube.com/playlist?list=PLAoPd6_V-DHE）：
- 第 1 节课 一条公式，用文字导演声音：https://youtu.be/WmrGddSwYXo
- 第 2 节课 不切段一次出，再用标签管住每一句：https://youtu.be/NB7ZR2EMMLk

## 一条公式

**一句台词 + 声场 / 时间 / 遮挡 + 不要什么。**

1. **一句台词**：逐字写出，标明谁说、隔着什么（电话、对讲机、车窗）。早测版不接受只有音效的请求，所以画面里没人说话时，agent 会补一句对讲机或画外音，并告诉你为什么。
2. **听的人在哪、大约几秒发生什么、中间隔着什么。** 时间写成「约 X 秒」，因为它只会大致照排。
3. **不要什么。** 默认：不要背景音乐，不要旁白，不要念出说明。

另外两条：**文字比参考优先**（想让它学参考音频，就少写风格词）；听出哪里不对，**只改提示词里对应的那一段**。

## 价格和限制都有日期

仓库里所有价格、积分、限制和模式名，都是**原文 2026 年 11 月下旬早测版（11 月 27–28 日）的情况，以产品当前页面为准**。skill 每次引用数字都会带上这句；你告诉它页面变了，它就按新数重算。

## 八个场景

| 场景 | 你想要 | 模式 |
|---|---|---|
| `video_dub` | 给一段视频配齐声音 | 「全能配音」+ 视频 |
| `game_sfx` | 能进游戏引擎的单动作音效 | 稀疏画面 →「全能配音」→「音频分离」→ 按帧截取 |
| `reference_style` | 「要像这段声音」 | 「全能配音」+ 最多 6 段参考 |
| `my_voice_narration` | 口播用你自己的嗓音 | 「全能配音」，不传视频，选「我的音色」 |
| `text_only_long` | 有声书、广播剧 | 「全能配音」，不传视频 |
| `sound_vignette` | 几秒的声音小戏 | 「全能配音」，不传视频，多抽几条 |
| `tts_tagged` | 每句话的叹气、轻笑、停顿 | 「文本朗读」· SeedTTS 3.0 |
| `translate_avatar` | 出英语、日语版，数字人说外语 | 「视频翻译」，再重对口型 |

## 仓库里有什么

```
skills/
  seed-audio-director/
    SKILL.md                          边界、要问什么、六步、各场景规则
    templates/output-card.md          提示词 + 操作卡 + 积分 + 验收清单（中英）
    templates/examples.md             每个场景一段新写的示例提示词
    templates/tts-tags.md             SeedTTS 3.0 标签规则、原文确认过的 5 个标签、示例
    references/method.md              公式、两个模型、四个模式、六个坑、什么时候用哪个
    references/pricing-and-limits.md  积分价格、怎么估、扣费规律、硬限制
    references/field-notes.md         原文逐项实测结果
```

## 安装

先把仓库克隆到本机：

```bash
git clone https://github.com/oldcai/seed-audio-director-skill ~/seed-audio-director-skill
```

**Claude Code**：全局放 `~/.claude/skills/`，或只给某个项目放 `.claude/skills/`。

```bash
# 全局
mkdir -p ~/.claude/skills
cp -R ~/seed-audio-director-skill/skills/seed-audio-director ~/.claude/skills/

# 或只给当前项目
mkdir -p .claude/skills
cp -R ~/seed-audio-director-skill/skills/seed-audio-director .claude/skills/
```

**Google Antigravity**：放进工作目录的 `.agents/skills/`。

```bash
cd ~/my-sound-project        # 换成你自己的文件夹
mkdir -p .agents/skills
cp -R ~/seed-audio-director-skill/skills/seed-audio-director .agents/skills/
```

装好后新开一个对话，问一句「当前加载了哪些 skills？」，确认 `seed-audio-director` 在。

## 怎么开始

把画面和你脑子里的声音说出来：「12 秒，地铁站台，约 5 秒列车进站，有站台广播，一个男人小声抱怨又晚点了，不要音乐。」agent 会判断场景、检查硬限制，交回一段可以直接粘贴的提示词、点哪里、大概花多少积分、生成后听什么。生成、听一遍，告诉它哪里不对，它只改那一段。

## 局限

- skill 只写提示词，不调用任何 API，也不碰你的即梦账号。
- 价格、限制、菜单和模型表现来自一次早测，随时可能变。
- 实测结果是原文作者用自己的素材测的，你的结果会不一样。
- 早测版里秒级时间点不可靠，准备好在剪辑软件里挪一挪。
- 只克隆你自己的声音，或已经得到本人同意的声音。

## License

MIT，见 [LICENSE](LICENSE)。
