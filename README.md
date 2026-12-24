# 白銀の城 攻略書庫

非公式攻略サイト。全攻略カテゴリを網羅する総合攻略書庫。

## GitHub Pages
1. `ams-v-livers/silver-palace-guide` の main ブランチのルートに全ファイルを配置する。
2. Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save。
3. 公開URL：`https://ams-v-livers.github.io/silver-palace-guide/`

管理サイトから `data/catalog.json` が更新されると、GitHub Pages の再配信後に公開内容に反映されます。
公開リポジトリの内容は誰でも閲覧可能です。非公開の下書きや秘密情報を置かないでください。

## 開発
Node.js 22以降。npm install、npm run build。app.js を再生成します。データはビルドと別管理です。
情報は非公式攻略資料を参考に要約しています。マップはサイト内で街区・地点を閲覧できます。地図画像と正確なピン座標は管理画面から登録してください。

キャラ別コンボでは属性・戦闘ロール、入力順（縦棒区切り）、ゲージ・派生条件の説明を管理できます。ゲーム内訓練で確認して随時更新してください。
