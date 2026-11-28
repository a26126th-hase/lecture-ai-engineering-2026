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

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` の 1 行を書き足した。エージェント側の `app/mcp_servers.json` と `app/mcp_agent.py` は変えていない（`git status` で変更が `app/mcp_server.py` だけであることを確認）。
  - `uv run python -m app.mcp_agent --list-tools` で一覧を確認し、`--trace "第2回では何を学びますか？"` で質問し、`uv run pytest -q` を実行した。
- 結果：
  - 一覧のツールが 7 個から 8 個に増え、`glossary_get_lecture_summary`（説明文「指定した回（1始まりの整数）の講義の要点を返す。」、引数 `{"lecture": {"title": "Lecture", "type": "integer"}}`）が表示された。
  - 質問では `[tool call]   glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、`data/lectures/02.md` の内容をもとに「ファインチューニングとLoRA」（事前学習との違い、SFT、PEFT と LoRA、Colab での LoRA 演習）と答えた。モデル応答は 2 回。
  - `uv run pytest -q` は 23 passed。
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツール一覧を問い合わせるので、サーバー側に 1 行足すだけで、クライアント側のコードも設定も触らずに新しいツールが使えた。第3回のように関数を直接登録する方式だと、エージェント側のコードを書き換える必要があった点と対照的。
  - 「第2回では何を学びますか？」には、`search_glossary` ではなく `get_lecture_summary` が迷わず選ばれた。docstring の「『第3回では何を学ぶ？』のように、回の内容や関係を聞かれたときに使う」という例文が、ツール選択の手がかりとしてそのままモデルに効いていると思う。
  - 引数の `lecture` は `int` の型ヒントから `"type": "integer"` になっていたが、範囲（1〜7 など）はスキーマに出ない。範囲外の回を渡されたときにどう振る舞うかは、関数の返り値の設計次第になる（実装レベルの課題につながる）。
  - 疑問：サーバーのツールが増えたとき、クライアントが起動済みのまま一覧の変化を受け取る仕組み（MCP の `notifications/tools/list_changed`）は、今回の Pydantic AI のクライアントでも使われているのか。
