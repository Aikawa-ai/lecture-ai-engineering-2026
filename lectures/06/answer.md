# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
`glossary_search_glossary`

- STEP 2 の [tool call]：
`[tool call]   glossary_search_glossary({'query': '3レベル'})`

- STEP 3 の [tool call]：
`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`

- STEP 4 の [tool call]：
`[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})`

- 気づき・疑問：
AWS の検索では、日本語と英語の検索語で同じツールが2回呼ばれた。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：
`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加した。

- 結果：
`--list-tools` に `glossary_get_lecture_summary` が表示された。
「第2回では何を学びますか？」に対し、`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が出力され、第2回「ファインチューニングとLoRA」の要点が返った。
`uv run pytest -q` は実行した21件のテストがすべて合格し、テスト全体に4.39秒かかった。

- 気づき・疑問：
用語集のMCPサーバーにget_lecture_summaryを登録したところ、AIエージェントが起動時に取得するツール一覧にglossary_get_lecture_summaryが表示された。「第2回では何を学びますか？」と聞くと、そのツールが実際に呼び出された。
