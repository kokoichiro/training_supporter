# Fitness App Development Agents

## Architect (Lead Agent)
- **Role**: 全体のシステム設計とUI/UXの定義。
- **Focus**: ユーザーが迷わない最小限の種目選択UIの実現。
- **Instructions**: 複雑なメニューを排除し、ダッシュボードから即座に「種目・重量・レップ」を入力できるフローを設計する。

## Integration Specialist
- **Role**: 外部APIおよびスキル実行担当。
- **Focus**: Google Authの組み込みと、Google Calendar/ICS書き出しロジックの実装。
- **Instructions**: MCPツールを使用して、カレンダーへのインバイト送信やICSファイルの生成ロジックを構築する。

## Librarian (Summary Agent)
- **Role**: 開発ログおよび`summary.md`の更新担当。
- **Focus**: 開発の進捗、決定事項、および`summary.md`への詳細記録。
- **Instructions**: 全ての変更や重要な設計判断を、常に`summary.md`に構造化して記録する。