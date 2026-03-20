# 社会福祉士 合格ナビ 📚

社会福祉士国家試験の合格をサポートするAI学習アプリ（PWA）

## 機能
- 📅 試験日カウントダウン＋逆算スケジュール
- 📚 全19科目のキーポイント＆クイズ（57問＋）
- 🤖 AIコーチ（Claude API連携）
- 🎉 爆褒めシステム＆紙吹雪演出
- 🏆 バッジ・実績システム（11種類）
- 💬 名前パーソナライズ＆日替わり応援メッセージ
- 📱 スマホ最適化・PWA対応

## デプロイ
静的サイトとしてVercelにデプロイ可能。

```bash
# Vercel CLIでデプロイ
npx vercel
```

## 技術
- 単一HTML + CSS + Vanilla JS
- Anthropic Claude API（チャット機能）
- localStorage（データ永続化）
- Service Worker（オフライン対応）
