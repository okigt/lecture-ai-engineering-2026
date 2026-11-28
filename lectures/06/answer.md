# 第6回 解答

## 演習

- STEP 1: 直接登録はsearch_materials、MCP経由はglossary_search_glossary。

### STEP {step} の実行結果

```text
[tool call]   glossary_search_glossary({'query': '3レベル'})
```

### STEP {step} の実行結果

```text
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
```

### STEP {step} の実行結果

```text
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
```

- 用語集、fetch、AWS Knowledgeの3種類で、ツール呼び出しと戻り値を確認した。

## 宿題

- 取り組んだレベル：基礎
- 変更：app/mcp_server.pyにserver.tool()(tools.get_lecture_summary)を1行追加。
- 結果：ツール一覧にglossary_get_lecture_summaryが追加された。エージェント側のコードと接続設定は演習完了時から変更していない。
- 質問：第2回では何を学びますか？

```text
[model] gemini-3.5-flash-lite
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[usage] 入力 5,942 tokens / 出力 275 tokens / モデル応答 2 回
```

- 戻り値：第2回の講義要点が返され、モデルがその内容に基づいて回答した。
- 検証：uv run pytest -q → 21 passed in 4.19s

AI支援で実装・実行・結果整理を行い、記載した結果はCodespaces上の実行表示で確認した。実装・発展レベルの宿題には取り組んでいない。
