## ActionStack

- Undo, Redo機能のために操作のログをとっておくためのクラス
- ロード時、新規作成時にクリア
- あらゆるboard変更操作に伴いスタックされる


## Action

- Undo, Redoされる操作単位
- AtomicActionのリストを持つ
- 可逆変換可能
  - 逆操作：AtomicListの中身について逆からRevertを実行

### アクション一覧

- キーボード入力
  - カーソル移動　⇒　なし
  - 数字入力
    - 解答モード：非ヒントマスへの入力、仮定レベル依存
    - 問題モード：ヒントの入力＋？ヒント
  - 候補入力（解答モード and 空白マスに対して）
  - 除外候補入力（問題モード and ？マスに対して）



## AtomicAction

原始的な操作。逆演算に相当する操作とペアになる。
- numcreate(cpos, num, klevel)
- numdelete(cpos, num, klevel)
- kouhoon(cpos, num, klevel)
- kouhooff(cpos, num, klevel)
- exkouhoon(cpos, num)
- exkouhooff(cpos, num)