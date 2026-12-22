# このリポジトリで動く Claude への指示

## 【絶対】ギミックの操作はすべて MCP `gimic` 経由（2026-12-23 本人指示）
申請（👹Fail👹／🥳Success🥳）・日報・👤🏢リスト・タスクなど、ギミックへの読み書きは MCP `gimic` の道具（gimic_application_* / gimic_report_* / gimic_day / gimic_list_* / gimic_task_*）だけで行う。スキル gimic-success-fail・daily-report-entry にあるアプリ・Chrome・Web 版の操作より、この節を優先する。

- Web 版（gimic-sys.pages.dev）をブラウザで開く・Playwright 等で自動操作する・アプリを computer-use で操作する、はしない。
- クラウドのセッションでは MCP `gimic` が読み込まれていないので、本人の Mac（MacBook-Air-F）を接続し、Mac 上で `/opt/homebrew/bin/node ~/gimic-bot/mcp-call.mjs <道具名> '<JSON 引数>'` を実行して同じ MCP サーバーを呼ぶ（`list` で道具の一覧と引数）。Mac を接続できない時は操作せず、その旨を伝える。
- MCP に道具が無い操作・MCP で断られた操作は、代わりの手段でやらず、その都度「MCP でできないこと・理由」を本人に伝えて指示を待つ。
- 申請の送り方の細目（確認なしで送る・Pt は鋳型の既定値・「🍔上田」は案件🍔＋対象者 上田 など）は Mac の `~/.claude/CLAUDE.md` の同名の節に従う。
