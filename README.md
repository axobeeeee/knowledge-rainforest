# 知识雨林 · Knowledge Rainforest

在 3D 雨林里刷间隔复习知识卡片。内置一层 108 张地球科学卡片（9 个模块），也可以输入任意主题，用你自己的 API key 让 AI 生成一层新卡片。

A spaced-repetition flashcard app set in a 3D rainforest. It ships with a built-in layer of 108 Earth-science cards (9 modules), and you can create your own layers on any topic — an AI generates the cards using your own API key.

**Live demo:** https://axobeeeee.github.io/knowledge-rainforest/

## 玩法 · How it works

- **划卡判定**：右滑「记住了」；没翻面时左滑先翻面看讲解，翻面后再左滑才是「没记住」。点按翻面，底部三按钮和键盘（← → 判定、空格翻面）也可以。没记住的卡本轮还会再出现。
- **间隔复习**：记住后按 1 / 3 / 7 / 14 / 30 / 60 天的阶梯拉长复习间隔，没记住则重置并在次日再现。每轮先复习到期的卡，再学 12 张新卡；也可以按模块筛选、提前复习学过的。
- **地球科学层**：108 张卡，覆盖同位素与碳循环、构造地质、矿物与岩石、地球历史与古生物、海洋与大气、行星科学、土壤生态与资源、定量计算、考试策略。每张卡背面有讲解和「记忆钩子 · 易错提醒」。
- **自建林层（AI 生成，自带 key）**：点「＋ 创建新的林层」，写下主题（也可以粘贴或上传 txt/md 资料），AI 会生成 24–36 张卡、分成 3–6 个模块。自建层可以删除，进度和地球科学层分开算。
- **3D 雨林**（three.js 程序化生成）：低多边形树冠、藤蔓、阳光光束、萤火虫，指针视差；环境音效全部用 Web Audio 合成（雨林底噪、鸟鸣、虫鸣、翻卡声），可开关。
- **数据只在本地**：进度、自建层和设置都存在浏览器 localStorage 里，没有账号、没有服务器。换浏览器或清缓存会丢进度。

## AI 生成与 API key

生成卡片需要你自己的 API key，支持任意 OpenAI 兼容 API：

- 默认 DeepSeek：地址 `https://api.deepseek.com`，模型 `deepseek-chat`；地址和模型都可以在「AI 生成设置」里改（例如 OpenAI 填 `https://api.openai.com/v1`）。
- **Key 只保存在你浏览器的 localStorage 里，不写进代码、不上传任何服务器**；生成请求由你的浏览器直连你填的 API 地址。页面里有「清除 key」按钮。
- 没有 key 也能正常刷内置的地球科学层；创建新林层时页面会引导你填 key。生成失败（key 无效、超时、API 不允许浏览器直连等）会明确报错，不会假装生成成功。

## Features (English)

- **Swipe to grade**: swipe right for "remembered"; swipe left once to flip and read the explanation, left again to grade "forgotten". Tap to flip; bottom buttons and keyboard (←/→, space) work too. Forgotten cards reappear within the session.
- **Spaced repetition**: remembered cards climb a 1/3/7/14/30/60-day ladder; forgotten cards reset and return the next day. Each session reviews due cards first, then up to 12 new ones. Filter by module or practice early.
- **Built-in Earth-science layer**: 108 cards across 9 modules, each with an explanation and a memory hook / common-trap note on the back.
- **Create your own layer (AI, bring your own key)**: name a topic, optionally paste or upload notes (txt/md), and an AI generates 24–36 cards in 3–6 modules. Custom layers can be deleted; progress is tracked per layer.
- **3D rainforest** (procedural three.js): low-poly canopy, vines, sun shafts, fireflies, pointer parallax. Ambience and UI sounds are synthesized with Web Audio — no audio files. Toggleable.
- **Local-only data**: progress, custom layers, and settings live in your browser's localStorage. No account, no server.

### API key

Card generation uses **your own API key** with any OpenAI-compatible API (defaults: DeepSeek, `https://api.deepseek.com`, model `deepseek-chat`; base URL and model are editable in AI 生成设置 / AI settings). **Your key is stored only in your browser's localStorage — never in the code, never uploaded to any server**; requests go straight from your browser to the endpoint you configured. Without a key, the built-in Earth-science layer still works fully; creating a layer prompts you to add a key. Failures (invalid key, timeout, CORS-blocked endpoint) are reported clearly instead of faking success.

## 本地运行 · Run locally

直接用浏览器打开 `index.html` 即可——单个自包含文件（three.js 已内嵌，离线也能刷内置卡；AI 生成是唯一需要联网和你自己的 API key 的功能）。

Open `index.html` in a browser. That's it — a single self-contained file (three.js embedded, works offline; AI generation is the only feature that needs a network connection and your own API key).

## License

[MIT](LICENSE)
