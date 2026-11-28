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

基礎課題の検証はこれから実行する。
