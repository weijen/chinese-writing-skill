# Chinese Writing Skill（中文寫作 — 避開 AI 句法地雷）

> An [Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) that helps Claude write or rewrite **Chinese** prose (Traditional or Simplified) so it doesn't read like AI output. Triggered automatically when you ask for help drafting, polishing, ghostwriting, or de-AI-ifying Chinese articles, posts, essays, or marketing copy.

這是一個 Claude / Claude Code 用的 **Agent Skill**。當你請 AI 幫忙寫中文文章、貼文、文案、讀書心得，或把現成的草稿「改得不像 AI 寫的」時，Claude 會自動套用這份守則，主動拆掉 AI 模型最常見的八種句法習慣。

---

## 安裝 Install

把這個 repo clone 到 Claude 讀取 skill 的資料夾下。**目標資料夾名稱要和 `SKILL.md` 裡的 `name: chinese-writing` 一致**，所以 clone 時要指定目錄名：

### Claude Code（個人 skill，跨專案都可用）

```bash
git clone https://github.com/weijen/chinese-writing-skill.git \
  ~/.claude/skills/chinese-writing
```

### Claude Code（單一專案 skill）

```bash
cd /path/to/your/project
git clone https://github.com/weijen/chinese-writing-skill.git \
  .claude/skills/chinese-writing
```

驗證安裝：在 Claude Code 裡輸入 `/skills`，應該會看到 `chinese-writing` 出現在清單中。

---

## 何時會自動觸發 When It Triggers

Claude 看到下列任何情境/詞彙時會自動載入這個 skill：

- 寫文章、寫文案、寫貼文、寫 newsletter、寫廣告詞
- 改稿、潤稿、去除 AI 味、看起來不要像 AI 寫的
- 幫我寫一篇、幫小孩寫作文、讀書心得、書評、影評
- 把 ChatGPT / Claude / Gemini 產出的中文稿改成自然口吻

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

安裝後直接用自然語言請 Claude 寫就好，不需要手動呼叫：

```
幫我寫一篇 800 字的部落格貼文，主題是「為什麼我開始每天寫日記」，
讀者是 30 歲上班族。
```

Claude 會自動套用 `chinese-writing` skill，產出避開八大地雷的稿子。

如果要改稿：

```
這是我用 ChatGPT 產的草稿，幫我去除 AI 味，目標讀者是國中生：
（貼上草稿）
```

---

## 出處 Credits

這份 skill 整理自一位寫作超過 50 年的中文作家對 AI 文案常見毛病的觀察（八大地雷與配套工作流）。內容用 podcast 逐字稿為基礎彙整成可重用的寫作守則。

---

## 授權 License

MIT — 詳見 [LICENSE](./LICENSE)。
