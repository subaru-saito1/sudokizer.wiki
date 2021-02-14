## ActionStack

- Undo, Redo機能のために操作のログをとっておくためのクラス
- ロード時、新規作成時にクリア
- あらゆるboard変更操作に伴いスタックされる


## Action

- Undo, Redoされる操作単位
- AtomicActionのリストを持つ
- 可逆変換可能
  - 逆操作：AtomicListを逆からInverseで実行

- アクション一覧
  - 数字入力
  - 候補入力
  - 除外候補入力
  - 解答消去
  - 候補消去
  - 候補埋め
  - 1ステップ
  - 全回答



## AtomicAction

原始的な操作。逆演算に相当する操作とペアになる。
- numcreate(cpos, num, klevel)
- numdelete(cpos, num, klevel)
- kouhoon(cpos, num, klevel)
- kouhooff(cpos, num, klevel)
- exkouhoon(cpos, num)
- exkouhooff(cpos, num)