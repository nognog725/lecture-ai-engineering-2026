# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`glossary_search_glossary({'query': 'Model Context Protocol'})`
- STEP 4 の [tool call]：表示なし（AWSのドキュメント検索では直接回答が生成された）
- 気づき・疑問：MCPを利用することで、用語集やWebサイト、AWSの公式ドキュメントなど、さまざまな外部情報と連携できることが分かった。また、複数のMCPサーバーを追加することでエージェントの機能を拡張できることを学んだ。一方で、設定を追加してもツール一覧に表示されない場合があり、サーバーの接続状態や設定方法を確認する必要があると感じた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - `app/mcp_server.py`を修正し、`get_lecture_summary`をMCPサーバーの公開ツールとして追加した。
  - `uv run python -m app.mcp_agent --list-tools`を実行し、`glossary_search_glossary`と`glossary_get_lecture_summary`の2つのツールが表示されることを確認した。
  - `uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"`を実行し、追加したツールが呼び出されることを確認した。
  - `uv run pytest -q`を実行してテストを行った。
- 結果：
  - MCPサーバーに講義要約を取得するツールを追加できた。
  - 第2回の講義内容として「ファインチューニングとLoRA」について正しく回答された。
  - トレースログから`glossary_get_lecture_summary({'lecture': 2})`が呼び出されたことを確認できた。
  - テストはすべて成功し、`21 passed`となった。
- 気づき・疑問：
  - MCPサーバー側のファイルを変更するだけで、新しいツールをエージェントから利用できることが分かった。
  - エージェント側のコードを変更せずにツールを追加できるため、MCPを利用すると機能を柔軟に拡張できると感じた。
  - `--trace`を使うことで、エージェントがどのツールを呼び出したのか確認でき、動作の理解やデバッグに役立つと分かった。