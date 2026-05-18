# Chinese Writing Skill（中文寫作 — 避開 AI 句法地雷）

> A portable **Agent Skill** that helps your AI coding assistant write or rewrite **Chinese** prose (Traditional or Simplified) so it doesn't read like AI output. Works with Claude Code, GitHub Copilot, Codex CLI, and any other tool that supports the Agent Skills format. Triggered automatically when you ask for help drafting, polishing, ghostwriting, or de-AI-ifying Chinese articles, posts, essays, or marketing copy.

這是一份通用的 **Agent Skill**，可在 Claude Code、GitHub Copilot、Codex CLI 等支援 Agent Skills 格式的工具上使用。當你請 AI 幫忙寫中文文章、貼文、文案、讀書心得，或把現成的草稿「改得不像 AI 寫的」時，AI 助手會自動套用這份守則，主動拆掉 AI 模型最常見的八種句法習慣。

---

## 出處 Credits

這份 skill 的內容 **啟發自（inspired by）** 吳淡如老師在 YouTube 頻道 [吳淡如人生實用商學院](https://www.youtube.com/@betty_wu) 上分享的這集影片：

> 🚩 [【吳淡如】EP5 — 為什麼你的 AI 文案這麼假？我用寫作超過 50 年的經驗告訴你 AI 寫文的 8 個地雷](https://www.youtube.com/watch?v=eIeqTmCM9Vo)

影片中，吳淡如老師以超過 50 年的中文寫作經驗，整理出 AI 中文文案最常見的八大句法地雷以及配套的工作流建議。本 repo 只是把這些洞見整理成可被 AI 助手自動觸發的 Agent Skill —— **所有原始觀察、例子與寫作經驗都來自吳淡如老師本人**，強烈建議直接觀看原片。

---

## 在 ChatGPT / Gemini 上使用（不用寫程式）Use in ChatGPT / Gemini

如果你不寫程式、平常只用 ChatGPT 或 Gemini 的網頁／App，可以走這條路。ChatGPT 和 Gemini 目前**不支援 Agent Skills 自動掃描**，但你可以把 `SKILL.md` 的內容塞進它們的「自訂指示」位置，得到 9 成的效果 — 少掉的 1 成只是「依關鍵字自動觸發」這件事，必須由你自己選擇進入對應的 GPT / Gem。

### ChatGPT：建一個 Custom GPT

1. 開啟 ChatGPT 左側選單 → **Explore GPTs** → 右上角 **Create**。
2. 切到 **Configure** 分頁,填欄位：
   - **Name**：`中文寫作助手`（或你喜歡的名字）
   - **Description**：`寫或改中文文章，避開 AI 句法地雷`
   - **Instructions**：把這個 repo 裡 [SKILL.md](./SKILL.md) **整份內容貼進去**（包括 YAML frontmatter 之後的全部正文；frontmatter 本身可省略）。
   - **Conversation starters**（選填）：`幫我寫一篇 800 字的部落格貼文`、`幫我把這份 ChatGPT 草稿去除 AI 味`
3. 右上角 **Create / Save**，選 **Only me** 或 **Anyone with the link**。
4. 之後要寫中文文章時，從左側「GPTs」清單點這個 GPT 開新對話即可。

> 如果你是付費用戶且常用，也可以改放到 **Projects** 的 system instructions，這樣該 Project 內所有對話都會自動套用。

### Gemini：建一個 Gem

1. 開啟 Gemini → 左側 **Gem manager**（或 **Gems** → **New Gem**）。
2. 填欄位：
   - **Name**：`中文寫作助手`
   - **Instructions**：把 [SKILL.md](./SKILL.md) 正文整份貼進去。
3. **Save**。
4. 寫中文文章時，從左側 Gems 清單切換到這個 Gem 再開始對話。

### 任何 LLM 介面：一次性使用

如果只是偶爾用、不想建專屬 GPT/Gem，直接在對話最前面貼這段提示：

```
請依照下列規則幫我寫中文文章：

（貼上 SKILL.md 全文）

---

我的需求：幫我寫一篇 800 字 ...
```

缺點是每開新對話都要重貼一次。

---

## 安裝 Install（給開發者：Claude Code / Copilot / Codex）

如果你用 Claude Code、GitHub Copilot、Codex CLI 等支援 Agent Skills 的 AI 編輯器，可以把這個 repo clone 到對應工具的 skills 資料夾，讓它依關鍵字**自動觸發**，不用手動切換 GPT/Gem。

通用指令（**資料夾名稱必須是 `chinese-writing`**，才會對應到 `SKILL.md` 裡的 `name`）：

```bash
git clone https://github.com/weijen/chinese-writing-skill.git \
  <SKILLS_DIR>/chinese-writing
```

把 `<SKILLS_DIR>` 換成你用的工具對應的路徑：

| 工具 | `<SKILLS_DIR>` |
|------|---------------|
| Claude Code（全域，跨專案都可用） | `~/.claude/skills` |
| Claude Code（單一專案） | `<專案根目錄>/.claude/skills` |
| GitHub Copilot | `~/.copilot/skills` |
| Codex CLI | `~/.codex/skills` |
| 其他支援 Agent Skills 的工具 | 該工具的 skills 目錄（請查它的文件） |

驗證（以 Claude Code 為例）：開 Claude Code 輸入 `/skills`，應該會看到 `chinese-writing`。

> 同時用多個工具的話，可以只 clone 一份，再用 `ln -s` 把它 symlink 到其他工具的 skills 目錄，這樣 `git pull` 一次就會同步到所有工具。

---

## 何時會自動觸發 When It Triggers

AI 助手看到下列任何情境/詞彙時會自動載入這個 skill：

- 寫文章、寫文案、寫貼文、寫 newsletter、寫廣告詞
- 改稿、潤稿、去除 AI 味、看起來不要像 AI 寫的
- 幫我寫一篇、幫小孩寫作文、讀書心得、書評、影評
- 把 ChatGPT / Claude / Gemini 等模型產出的中文稿改成自然口吻

**不會觸發的情境**：英文寫作、程式碼、純翻譯（直譯逐字）、詩／歌詞／文言文。

---

## 這個 skill 在做什麼 What It Does

主動避開 AI 中文寫作最常見的 **八個句法地雷**，並提供一份每次寫完／改完都要對照的自我檢查清單。

### 八個必避的 AI 句法地雷

| # | 地雷 | 一句話描述 |
|---|------|-----------|
| 1 | 「不是 X，而是 Y」 | AI 極愛先否定再肯定，連結論段都連寫三個。包括同義變體「不只是…而是」「並非…而是」。 |
| 2 | 囉嗦同義反覆 | 用「換言之」「也就是說」「更具體地說」串 6–8 句講同一件事，沒新資訊。 |
| 3 | 強行解釋情緒 | 「讓人感到」「讓人不禁」「這揭示了人們對 X 的渴望」這種替讀者下感受的句子。 |
| 4 | 強行升華 | 結論段硬拉到「人生」「時代」「結構性的」「本質性的」高度。 |
| 5 | 強行戲劇感 | 「這其實是一場…」「在那個瞬間…」這類為了戲劇效果硬塞的句型。 |
| 6 | 「有人說」稻草人 | 用「有人說」「很多人覺得」造一個沒人講過的反方來反駁。 |
| 7 | 直白情緒 + 翻譯腔「這」 | 句首一律用「這」當主詞、用直白詞講情緒（像英譯中的痕跡）。 |
| 8 | 空洞「高大上」包裝 | 看似金句、其實沒有資訊量的華麗句子。 |

### 配套工作流

- **設定明確讀者年齡層**，並刻意降低一級（高中作文就告訴 AI「國二學生」）。
- **想砍字數別一次砍太多**，分兩階段（1000 → 700 → 目標字數），不然 AI 會把結構砍崩。
- **批判性合作**：AI 寫得空、寫得假，要當場指出並要求重寫。
- **自我檢查清單** + 一條 regex，寫完一鍵掃完八個地雷。

完整內容請見 [SKILL.md](./SKILL.md)。

---

## 使用範例 Example

安裝後直接用自然語言下指令就好，不需要手動呼叫：

```
幫我寫一篇 800 字的部落格貼文，主題是「為什麼我開始每天寫日記」，
讀者是 30 歲上班族。
```

AI 助手會自動套用 `chinese-writing` skill，產出避開八大地雷的稿子。

如果要改稿：

```
這是我用 ChatGPT 產的草稿，幫我去除 AI 味，目標讀者是國中生：
（貼上草稿）
```

---

## 授權 License

MIT — 詳見 [LICENSE](./LICENSE)。
