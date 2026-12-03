# Claude Code学習メモ
- Claude CodeはClaudeにコマンド実行やファイルを編集するツールを与えたもの　例: Read / Edit / Write / Bash / Grep
- Claudeは各ツールの名前と説明を読み、必要なときに自分で呼ぶ
- 権限モード：Shift+Tabで default → acceptEdits → plan と切り替え可能
- default：コマンド実行やファイル書き込みに許可求める
- acceptEdits：読み取り、ファイル編集、作業フォルダ内の基本コマンド(mkdir、mv、rmなど)
- plan：read onlyで読み取って実装計画を立てる
- auto：すべで確認なしで実行＋判別チェック
- dontAsk：許可したもののみ実行可能、それ以外は拒否
- bypassPermissions：チェックなしですべて実行
- コマンド実行は許可なしにするとミスを予防できないので注意
- CLAUDE.md: 常に読み込まれるプロジェクトの説明書(概要、コマンド、ルール、注意点)
- Skills: 必要なときに使う知識・手順(繰り返す作業をまとめる)
- 公式の一番のおすすめ: 検証手段(テスト、スクショ、期待出力)を渡す
‐ Plan Mode で先に計画させる
- ルールを全部大文字・強調で書かない → 今のモデルは指示に忠実なので効きすぎる。普通の文で理由を添える
- 「もっとよく考えて」と書かない
- be ambitiousは有用　基本は要件を満たす最小限のものを作る　be anbitious後に「何まで欲しいか」を具体的に並べることでどこまで作れば完成かを正確に分かって貰えるので、作り漏れ、後から機能の追加、余計なものを作るなどを防止できる
- claude codeが考える指示(Deterministic instructions)とユーザー側が決める指示を使い分ける(Non-deterministic instructions)
- Deterministic instructions：CLAUDE.mdなどモデル(Claude)が読み取ってどう扱うかを判断する指示
- Non-deterministic instructions：ハーネス(Claude Code)が必ず守ったり、実行しなければならない指示　フック、拒否ルール、管理設定など
- トークン消費はDeterministic instructionsがeffortレベルやclaudeのペース判断　Non-deterministic instructionは-p と併用する--max-turnsや--max-budget-usdでこちらが指定
- 基本は非決定で行う　deterministic instructionは基本、モデルの判断関係なしで特定の結果が起きるように制御したり、絶対に禁止する事項を伝えるときに使う
- プロンプトは具体的に書く
- 理由：Claudeがまだ持っていない情報を追加するから　Claudeはコードから読み取れないこと、リポジトリから見つけられないことを勝手にユーザーの思惑通りに判別できない　　妥当な案が複数あるときも同じくこちらが決め必要がある
- 与え方
- ファイル：@パス(@docs/specみたいに@とパスにスペース入れない)　でファイルの場所を教えるとその内容をメッセージに含められる
- スクショ添付
- コマンドの出力を |　で渡す
- ワークフロー：explore→plan→code→commit
- Planモードで探索、計画を行う　シェルコマンドでファイルを読み取って探索し、情報を収集、計画を立てる
- プロンプトは、どこで作業をして、どんな依存関係があるのかなどを送る
- 計画がよさそうなら`approve`を選択
- Planモードで計画を立てていることで、途中で問題が起きても、Claudeは「元の計画では何をするつもりだったか」を踏まえて次の手を考えられる
- codeのフェーズでは、「成功基準の定義」「ツールの追加」(ブラウザ制御をする拡張機能Claude in Chromeなど)「テスト」を用意することでスムーズに進む
- commitでは変更に満足すれば、その変更をpushできる
- サブエージェントのコードレビュアーで作業内容を確認できる


## "/"コマンド
- /init：コードを読み取ってCLAUDE.mdを作る
- /doctor：CLAUDE.mdなどセットアップ全体を点検する　設定ファイルが壊れていないか、使っていない拡張がないか、CLAUDE.mdに削れる行がないかなど
- /doctor prompt-audit：指示の矛盾、存在しないファイルへの参照、古いモデル向けの指示を指摘する
- /model：モデル選択
- /usage：使用量確認
