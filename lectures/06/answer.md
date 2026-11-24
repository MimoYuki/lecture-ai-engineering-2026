# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'Model Context Protocol'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"Using versioning" "Amazon S3"'})
- 気づき・疑問：設定ファイルにサーバーを追加するだけで、エージェントから外部ツールを利用できることが分かった。また、設定ファイルの階層構造が正しくないと、ツールが認識されないことも確認した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->


- 取り組んだレベル：基礎 
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、講義の要点を取得するツールを公開した。
- 結果：ツール数が7個から8個に増加し、第2回についての質問で `glossary_get_lecture_summary({'lecture': 2})` が呼び出された。また、21件のテストがすべて成功した。
- 気づき・疑問：サーバー側に1行追加するだけで、エージェント側のコードや設定を変更せずに新しいツールを利用できることを確認し、MCPによる機能拡張の容易さを理解した。
