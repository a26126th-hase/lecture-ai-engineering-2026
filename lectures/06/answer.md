# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
- 気づき・疑問：
  - `agent.py --list-tools` と `mcp_agent.py --list-tools` は、どちらも「名前・説明文・引数」の同じ形でツールが並んだ。モデルから見ると、関数を直接登録しても MCP 経由でも区別がつかないことが分かった。
  - STEP 3 では、URL の要約を頼んだだけなのに、`fetch_fetch` のあとで `glossary_search_glossary({'query': 'MCP'})` も呼ばれ、回答に「関連する回」が付いた。`INSTRUCTIONS` の指示に従って、複数サーバーのツールを組み合わせている。
  - STEP 4 では、1 回目は日本語の検索語で `search_documentation` を呼び、結果が S3 のメタデータ検索などずれたものだったため、2 回目に英語の検索語（'Using versioning in S3 buckets'）で検索し直していた。ツールの結果を見て、モデルが自分で引数を変えている。
  - AWS のツール名は `aws_aws___search_documentation` のように `aws` が二重になった。サーバー側のツール名がもともと `aws___search_documentation` で、そこに設定ファイルのキー `aws` と `_` が前に付くため。設定ファイルのキー名は、ツール名の重複を防ぐ接頭辞として効いている。
  - fetch の返り値は 1 万トークン近くあり、入力トークンが STEP 2（715）の 10 倍以上になった。外部のツールを足すと、返り値の大きさがそのままコストに効く。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
