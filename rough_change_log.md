# 大まかな変更履歴

## 2026/09/29 v1.0.3
* [修正] ベースウェア判定動作が正常に動いていなかったので修正
* [修正] KeyPressCommand_Check_Main関数の誤記で正常に動いていなかったので修正
* [変更] 未使用の無意味な変数定義を削除

## 2026/04/12 v1.0.2
* [修正] [先日の更新](https://github.com/lost-nd-xxx/LilyNovelPlayer/wiki/rough_change_log/_edit#20260411%E5%B7%BB%E3%81%8D%E6%88%BB%E3%81%97%E6%B8%88%E3%81%BF-v101)の原因がSSP側で修正された（SSP 2.7.98）ため、巻き戻しました
  * バルーン画像が完全な透明に戻りました

## 2026/04/11(**巻き戻し済み**) v1.0.1
* [修正] [新しめのSSPで文字外周のアンチエイリアスが意図しない状態になる問題を修正](https://github.com/lost-nd-xxx/LilyNovelPlayer/commit/00b867254dd32a993bad966ce007b242b5c6d70e)
  * バルーン画像が完全な透明ではなくなります（R1,G1,B1、ほぼ透明に近い黒）
  * ネットワーク更新では更新されないので、アーカイブ上書き更新が必要です

## 2026/01/14
* [変更] [ベースウェアに応じた画面構築・復旧処理を追加](https://github.com/lost-nd-xxx/LilyNovelPlayer/commit/ec35db3eb11f056180e1be1ff08e7e8a618e83ab)
* [変更] [LICENCE.md を更新（LNP全体のライセンスを設定）](https://github.com/lost-nd-xxx/LilyNovelPlayer/commit/cab076f56a47637f00342931ac8ed605eb3ac261)
* [修正] [install.txtのcharset指定の誤りを修正](https://github.com/lost-nd-xxx/LilyNovelPlayer/commit/a51ede26ad25b07eee3e41ae741c33c4b71fbf3e)


## [2024/07/15](https://github.com/lost-nd-xxx/LilyNovelPlayer/commit/f12a3bbe50af08724e65d3f2388dbb451e374871)
* [変更]音声再生中に最小化するとき、一時停止できるようにした
  * 音声再生中に最小化するとき、SSP本体設定で「最小化時に喋らない」を有効にしている場合でも、音声の再生を一時停止できるようにした

## 2024/05/26
* [修正]Issues#2の件を修正
  * コンフィグの「既読文章の文字色変更」を「しない」が反映されていなかった

## 2024/05/22
* [修正]Issues#1（htmlヘルプのコピーボタンが表示されていない）を修正
* [修正]htmlヘルプの素材リストのデザイン定義抜けを修正

## [2024/05/18 v1.0.0](https://github.com/lost-nd-xxx/LilyNovelPlayer/commits/v1.0.0)
* [変更] 文字コードをUTF-8へ変更
* [追加] 左右反転立ち絵同梱
* [削除] 立ち絵の`in_window`フォルダ以下を削除
* [削除] `satori_license.txt`を削除（`satori.dll`にライセンス文が含まれているため）
* [修正] 右クリックメニューの縦棒の雰囲気をシェルと統一
* [修正] マニュアル類を改修
* [修正] クリック待ちのやつの位置修正
* [追加] 右クリックメニューにマニュアルへのリンクを追加
* [変更] 右クリックメニューの画面復元とタイトルへ戻るを一つのカテゴリに詰めた
* [削除] サンプル用サプリメントに誤混入していた画像を削除
