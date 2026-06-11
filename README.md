# 新車価格シミュレーター (car-price-simulator)

車種・グレード・オプション構成から原価を積算し、複数の利益方式で販売価格を検討するためのシミュレーターです。単一HTMLファイルで動作し、サーバーは不要です。

## 使い方

`index.html` をブラウザで開くだけで動作します。

## 機能

- 車種選択: 軽自動車A / 乗用車B / SUV C（車種ごとに需要規模・価格感応度・オプション設定が変化）
- グレード・オプション選択による原価の自動累積（依存関係・排他制約対応）
- 利益方式の比較: 利益率方式 / 固定利益額 / 競合基準
- 価格弾力性分析: ダミー販売実績からの回帰推定。データ蓄積量を増やすと信頼区間が狭まる様子を可視化
- 構成価値分析: パーツ別の顧客価値（WTP）モデル。同じ価格でも構成内容で売れ行きが変わることを表現

## データについて

現在は全データがダミー（`index.html` 内の `MODELS` / `OPTION_CATALOG` 定数）です。実データに差し替える場合はこの2つの定数を編集してください。

## GitHubへのプッシュ手順（PowerShell）

GitHubで空のリポジトリ（例: `car-price-simulator`）を作成してから:

```powershell
cd C:\Users\mura5\Documents\gitrepos\car-price-simulator
git init
git add .
git commit -m "Initial commit: price simulator with elasticity and value analysis"
git branch -M main
git remote add origin https://github.com/<あなたのユーザー名>/car-price-simulator.git
git push -u origin main
```

GitHub CLI (`gh`) を使う場合はリポジトリ作成からプッシュまで一括でできます:

```powershell
cd C:\Users\mura5\Documents\gitrepos\car-price-simulator
git init
git add .
git commit -m "Initial commit"
gh repo create car-price-simulator --private --source=. --push
```

## GitHub Pagesでの公開（任意）

リポジトリの Settings → Pages → Branch を `main` / root に設定すると、
`https://<ユーザー名>.github.io/car-price-simulator/` で公開できます。
