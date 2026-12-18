# dagashiya
ブラウザゲーム『放課後、100円玉握りしめて。』試作版

## テスト版と本番
- 本番：https://nakaji5150-arch.github.io/dagashiya/ （`proto/`）
- テスト版：https://nakaji5150-arch.github.io/dagashiya/test/ （`test/`）
- 直したものは、まず `test/` にだけ上げる。テスト版で遊んで GO が出たら、`test/index.html` を `proto/index.html` にコピーして本番に出す。
- 2つは同じファイル。置き場所で切りかわり、テスト版はセーブが本番と別で、開発用ボタン（次の日へ進む・日付をもとに戻す・セーブを消す）が常に出る。
- 絵（`images/`）は両方で共有。新しい絵は、本番で使う前に見せてOKをもらう。
