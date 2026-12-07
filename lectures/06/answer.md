# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：
  `glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
  `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：
  - MCPサーバーを追加すると、エージェントから複数のツールを共通の方法で利用できることが分かった。
  - `glossary` は講座の用語検索、`fetch` はWebページの取得、`aws` はAWSドキュメントの検索に使われていた。
  - MCPサーバーごとにツール名へサーバー名が付くため、どのサーバーのツールか分かりやすいと思った。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py` に次の行を追加した。
    `server.tool()(tools.get_lecture_summary)`
  - `get_lecture_summary` をMCPサーバーのツールとして公開した。
  - `app/mcp_servers.json` に `fetch` サーバーとAWSのMCPサーバーを追加した。
- 結果：
  - ツール一覧に `glossary_get_lecture_summary` が表示された。
  - 「第2回では何を学びますか？」という質問で、
    `glossary_get_lecture_summary` が呼び出された。
  - 第2回の講義内容の要約が返ってきた。
  - `uv run pytest -q` を実行し、テストが100%成功した。
- 気づき・疑問：
  - MCPサーバーに関数を登録すると、エージェント側のコードを大きく変更せずにツールを追加できることが分かった。
  - ローカルのMCPサーバーだけでなく、URLで接続する外部MCPサーバーも利用できることが分かった。
  - 外部MCPサーバーを使う場合は、送信する質問やURLの内容に注意が必要だと思った。