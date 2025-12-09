## DB構成の概要

- 認証関連のDBと、センサーデータを保存するDBを物理的に分割する
  - この分割をすることで、保存するデータの特性に合わせて適切にDBを選択することができる
- また、認証関連の情報と、センサーデータなどの数値データはデータの重要性も異なるため、DBを分けておくことで、管理コストを下げられる
  - リスク境界を明確にできる

## 実装上の注意
- sensor_data テーブルの device_id
  - センサーデータテーブルのdevice_idの紐づけはアプリケーションで行う。そのため、単なる uuid 型のカラムとなっている
- 注意点としては、DBレベルでの制約チェックが行われないため、存在しないIDのデータも書き込もうと思えば書き込めてしまいます。
- 対策として、アプリケーション側で書き込み前に Auth DB を参照してIDの有効性をチェックする
  - 「ログデータなので多少のゴミデータは許容する」という割り切り（パフォーマンス優先）も設計判断としてありえる
- インデックス: FKは無いが、デバイスごとのデータ検索は発生するため、インデックスの作成は必須
  - B-treeインデックスまたはHashインデックス

## ER図

```mermaid
erDiagram
    %% --- Database 1: Auth & Management (機密性：高) ---
    %% 物理コンテナ: db-auth (postgres)
    
    devices {
        uuid id PK "内部ID (Source of Truth)"
        varchar hardware_id UK "シリアル/MAC"
        varchar name
        enum status "ACTIVE/REVOKED"
        jsonb metadata "属性情報"
        timestamp created_at
    }

    certificates {
        bigint serial_number PK
        uuid device_id FK "devices.id への外部キー"
        text pem_raw
        timestamp valid_to
        boolean is_revoked
    }

    enrollment_tokens {
        uuid id PK
        uuid device_id FK "devices.id への外部キー"
        varchar token_hash
        timestamp expires_at
    }

    audit_logs {
        bigint id PK
        uuid target_device_id FK "devices.id への外部キー"
        varchar action
        text details
    }

    %% 内部のリレーション（FKあり・強整合性）
    devices ||--o{ certificates : "Has"
    devices ||--o{ enrollment_tokens : "Issues"
    devices ||--o{ audit_logs : "Logs"


    %% --- Database 2: Telemetry Data (機密性：中〜低) ---
    %% 物理コンテナ: db-telemetry (postgres/timescaledb)

    sensor_data {
        bigint id PK
        uuid device_id "インデックスのみ (FKなし)"
        jsonb payload "計測データ"
        timestamp recorded_at
    }

    %% --- Cross-Database Logical Relation ---
    %% DBが異なるためFKは貼れない。アプリ層でIDを紐付ける。
    %% devices --o{ sensor_data : "Logical Link (No FK Constraint)"
```