# 詳細設計書 — レシピ提案アプリ

> **バージョン:** 1.0 ｜ **作成日:** 2026年3月6日 ｜ **ステータス:** ドラフト
> **関連文書:** 要件定義書 v1.0

---

# 1. 技術スタック

## 1.1 全体構成

| レイヤー | 技術 | バージョン目安 |
|---|---|---|
| フロントエンド | React Native (Expo) | SDK 52+ |
| 言語 | TypeScript | 5.x |
| APIサーバー | Fastify + tRPC | Fastify 5.x / tRPC 11.x |
| ORM | Drizzle ORM | 0.36+ |
| データベース | Supabase PostgreSQL | PostgreSQL 15 |
| 認証 | Supabase Auth | - |
| リアルタイム同期 | Supabase Realtime | - |
| AIレシピ生成 | Google Gemini API | gemini-2.0-flash |
| プッシュ通知 | Firebase Cloud Messaging (FCM) | - |
| デプロイ (API) | Railway / Fly.io | - |
| 多言語対応 | i18next + react-i18next | - |

## 1.2 アーキテクチャ概要

```
┌─────────────────────────────────────────────────────────┐
│                    React Native (Expo)                   │
│  ┌──────────┐  ┌──────────┐  ┌────────────────────────┐ │
│  │ 画面/UI  │  │  状態管理 │  │  tRPC Client (型共有)  │ │
│  │          │  │ (Zustand) │  │  + React Query         │ │
│  └──────────┘  └──────────┘  └───────────┬────────────┘ │
└──────────────────────────────────────────┬──────────────┘
                                           │ HTTPS / WSS
                    ┌──────────────────────┴──────────────┐
                    │         Fastify + tRPC Server        │
                    │  ┌────────────┐  ┌────────────────┐  │
                    │  │  Router    │  │ Gemini Service │  │
                    │  │  (tRPC)   │  │ (Streaming)    │  │
                    │  └─────┬──────┘  └────────────────┘  │
                    │        │                              │
                    │  ┌─────┴──────┐  ┌────────────────┐  │
                    │  │ Drizzle ORM│  │  FCM Service   │  │
                    │  └─────┬──────┘  └────────────────┘  │
                    └────────┼─────────────────────────────┘
                             │
              ┌──────────────┴──────────────┐
              │     Supabase Platform       │
              │  ┌──────────────────────┐   │
              │  │    PostgreSQL DB     │   │
              │  ├──────────────────────┤   │
              │  │   Supabase Auth      │   │
              │  ├──────────────────────┤   │
              │  │  Supabase Realtime   │   │
              │  ├──────────────────────┤   │
              │  │  Edge Functions      │   │
              │  │  (Cron: 期限通知)    │   │
              │  └──────────────────────┘   │
              └─────────────────────────────┘
```

## 1.3 モノレポ構成

```
recipe-app/
├── apps/
│   └── mobile/                  # React Native (Expo)
│       ├── src/
│       │   ├── screens/         # 画面コンポーネント
│       │   ├── components/      # 共通UIコンポーネント
│       │   ├── hooks/           # カスタムフック
│       │   ├── stores/          # Zustand ストア
│       │   ├── i18n/            # 多言語リソース
│       │   │   ├── ja.json
│       │   │   └── en.json
│       │   ├── utils/           # ユーティリティ
│       │   └── trpc.ts          # tRPCクライアント設定
│       └── app.json
├── packages/
│   └── api/                     # Fastify + tRPC サーバー
│       ├── src/
│       │   ├── routers/         # tRPCルーター定義
│       │   ├── services/        # ビジネスロジック
│       │   │   ├── gemini.ts    # Gemini API連携
│       │   │   ├── notification.ts  # FCM連携
│       │   │   └── recipe.ts    # レシピ提案ロジック
│       │   ├── db/
│       │   │   ├── schema.ts    # Drizzle スキーマ
│       │   │   └── migrations/  # マイグレーション
│       │   ├── middleware/       # 認証ミドルウェア等
│       │   └── server.ts        # Fastifyエントリポイント
│       └── drizzle.config.ts
├── supabase/
│   └── functions/               # Edge Functions
│       └── expiry-alert/        # 賞味期限通知Cron
├── package.json                 # ワークスペース設定
└── turbo.json                   # Turborepo設定
```

---

# 2. データベース設計

## 2.1 ER図

```
┌──────────────┐       ┌──────────────────┐       ┌──────────────┐
│    users     │       │  group_members   │       │    groups    │
│──────────────│       │──────────────────│       │──────────────│
│ id (PK)      │──┐    │ id (PK)          │    ┌──│ id (PK)      │
│ email        │  └───>│ user_id (FK)     │    │  │ name         │
│ nickname     │       │ group_id (FK)    │<───┘  │ invite_code  │
│ avatar_url   │       │ role             │       │ created_at   │
│ locale       │       │ joined_at        │       └──────┬───────┘
│ fcm_token    │       └──────────────────┘              │
│ created_at   │                                         │
└──────┬───────┘                                         │
       │                                                 │
       │  ┌──────────────────┐                           │
       │  │ user_restrictions│                           │
       │  │──────────────────│                           │
       └─>│ id (PK)          │                           │
          │ user_id (FK)     │                           │
          │ ingredient_name  │                           │
          │ type             │                           │
          └──────────────────┘                           │
                                                         │
       ┌──────────────────┐      ┌──────────────────┐    │
       │   ingredients    │      │  shopping_items  │    │
       │──────────────────│      │──────────────────│    │
       │ id (PK)          │      │ id (PK)          │    │
       │ group_id (FK)    │<─────│ group_id (FK)    │<───┤
       │ name             │      │ name             │    │
       │ quantity         │      │ quantity         │    │
       │ unit             │      │ unit             │    │
       │ category         │      │ is_purchased     │    │
       │ expiry_date      │      │ recipe_id (FK)   │    │
       │ registered_by(FK)│      │ added_by (FK)    │    │
       │ created_at       │      │ created_at       │    │
       │ updated_at       │      └──────────────────┘    │
       └──────────────────┘                               │
                                                          │
       ┌──────────────────┐      ┌──────────────────┐    │
       │     recipes      │      │ cooking_histories│    │
       │──────────────────│      │──────────────────│    │
       │ id (PK)          │<─────│ id (PK)          │    │
       │ group_id (FK)    │      │ group_id (FK)    │<───┘
       │ title            │      │ recipe_id (FK)   │
       │ description      │      │ cooked_by (FK)   │
       │ ingredients_json │      │ cooked_at        │
       │ steps_json       │      │ is_favorite      │
       │ cooking_time_min │      │ created_at       │
       │ meal_type        │      └──────────────────┘
       │ generated_at     │
       │ created_at       │
       └──────────────────┘
```

## 2.2 Drizzle スキーマ定義

```typescript
// packages/api/src/db/schema.ts

import {
  pgTable, uuid, text, varchar, timestamp, date,
  integer, boolean, jsonb, pgEnum, uniqueIndex, index
} from "drizzle-orm/pg-core";

// ── Enums ──────────────────────────────────────────────

export const ingredientCategoryEnum = pgEnum("ingredient_category", [
  "vegetable",   // 野菜
  "fruit",       // 果物
  "meat",        // 肉
  "fish",        // 魚介
  "dairy",       // 乳製品
  "grain",       // 穀物
  "seasoning",   // 調味料
  "other",       // その他
]);

export const mealTypeEnum = pgEnum("meal_type", [
  "breakfast",   // 朝食
  "lunch",       // 昼食
  "dinner",      // 夕食
  "snack",       // 軽食
]);

export const restrictionTypeEnum = pgEnum("restriction_type", [
  "allergy",     // アレルギー
  "dislike",     // 苦手
]);

export const groupRoleEnum = pgEnum("group_role", [
  "owner",       // オーナー
  "member",      // メンバー
]);

// ── Users ──────────────────────────────────────────────

export const users = pgTable("users", {
  id:         uuid("id").primaryKey().defaultRandom(),
  authId:     text("auth_id").notNull().unique(),   // Supabase Auth UID
  email:      varchar("email", { length: 255 }).notNull().unique(),
  nickname:   varchar("nickname", { length: 100 }).notNull(),
  avatarUrl:  text("avatar_url"),
  locale:     varchar("locale", { length: 10 }).notNull().default("ja"),
  fcmToken:   text("fcm_token"),
  createdAt:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:  timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
});

// ── Groups ─────────────────────────────────────────────

export const groups = pgTable("groups", {
  id:         uuid("id").primaryKey().defaultRandom(),
  name:       varchar("name", { length: 100 }).notNull(),
  inviteCode: varchar("invite_code", { length: 20 }).notNull().unique(),
  createdAt:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex("groups_invite_code_idx").on(table.inviteCode),
]);

export const groupMembers = pgTable("group_members", {
  id:       uuid("id").primaryKey().defaultRandom(),
  groupId:  uuid("group_id").notNull().references(() => groups.id, { onDelete: "cascade" }),
  userId:   uuid("user_id").notNull().references(() => users.id, { onDelete: "cascade" }),
  role:     groupRoleEnum("role").notNull().default("member"),
  joinedAt: timestamp("joined_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  uniqueIndex("group_members_unique").on(table.groupId, table.userId),
]);

// ── User Dietary Restrictions ──────────────────────────

export const userRestrictions = pgTable("user_restrictions", {
  id:             uuid("id").primaryKey().defaultRandom(),
  userId:         uuid("user_id").notNull().references(() => users.id, { onDelete: "cascade" }),
  ingredientName: varchar("ingredient_name", { length: 100 }).notNull(),
  type:           restrictionTypeEnum("type").notNull(),
}, (table) => [
  uniqueIndex("user_restrictions_unique").on(table.userId, table.ingredientName, table.type),
]);

// ── Ingredients ────────────────────────────────────────

export const ingredients = pgTable("ingredients", {
  id:           uuid("id").primaryKey().defaultRandom(),
  groupId:      uuid("group_id").notNull().references(() => groups.id, { onDelete: "cascade" }),
  name:         varchar("name", { length: 200 }).notNull(),
  quantity:     varchar("quantity", { length: 50 }).notNull(),
  unit:         varchar("unit", { length: 30 }).notNull().default(""),
  category:     ingredientCategoryEnum("category").notNull().default("other"),
  expiryDate:   date("expiry_date").notNull(),
  registeredBy: uuid("registered_by").notNull().references(() => users.id),
  createdAt:    timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
  updatedAt:    timestamp("updated_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("ingredients_group_idx").on(table.groupId),
  index("ingredients_expiry_idx").on(table.groupId, table.expiryDate),
]);

// ── Recipes ────────────────────────────────────────────

export const recipes = pgTable("recipes", {
  id:             uuid("id").primaryKey().defaultRandom(),
  groupId:        uuid("group_id").notNull().references(() => groups.id, { onDelete: "cascade" }),
  title:          varchar("title", { length: 200 }).notNull(),
  description:    text("description"),
  ingredientsJson: jsonb("ingredients_json").notNull(),
  // 形式: [{ name: "鶏もも肉", quantity: "300", unit: "g" }, ...]
  stepsJson:      jsonb("steps_json").notNull(),
  // 形式: ["鶏肉を一口大に切る", "フライパンで焼く", ...]
  cookingTimeMin: integer("cooking_time_min").notNull(),
  mealType:       mealTypeEnum("meal_type").notNull(),
  generatedAt:    timestamp("generated_at", { withTimezone: true }).notNull().defaultNow(),
  createdAt:      timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("recipes_group_idx").on(table.groupId),
]);

// ── Cooking Histories ──────────────────────────────────

export const cookingHistories = pgTable("cooking_histories", {
  id:         uuid("id").primaryKey().defaultRandom(),
  groupId:    uuid("group_id").notNull().references(() => groups.id, { onDelete: "cascade" }),
  recipeId:   uuid("recipe_id").notNull().references(() => recipes.id),
  cookedBy:   uuid("cooked_by").notNull().references(() => users.id),
  cookedAt:   date("cooked_at").notNull(),
  isFavorite: boolean("is_favorite").notNull().default(false),
  createdAt:  timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("cooking_histories_group_idx").on(table.groupId, table.cookedAt),
]);

// ── Shopping Items ─────────────────────────────────────

export const shoppingItems = pgTable("shopping_items", {
  id:          uuid("id").primaryKey().defaultRandom(),
  groupId:     uuid("group_id").notNull().references(() => groups.id, { onDelete: "cascade" }),
  name:        varchar("name", { length: 200 }).notNull(),
  quantity:    varchar("quantity", { length: 50 }),
  unit:        varchar("unit", { length: 30 }),
  isPurchased: boolean("is_purchased").notNull().default(false),
  recipeId:    uuid("recipe_id").references(() => recipes.id),
  addedBy:     uuid("added_by").notNull().references(() => users.id),
  createdAt:   timestamp("created_at", { withTimezone: true }).notNull().defaultNow(),
}, (table) => [
  index("shopping_items_group_idx").on(table.groupId),
]);
```

## 2.3 Row Level Security (RLS)

Supabase Realtimeの購読を安全にするため、PostgreSQLのRLSポリシーを設定する。

```sql
-- 例: ingredientsテーブル
-- 同じグループに所属するユーザーのみ読み書き可能
ALTER TABLE ingredients ENABLE ROW LEVEL SECURITY;

CREATE POLICY "ingredients_group_access" ON ingredients
  FOR ALL
  USING (
    group_id IN (
      SELECT group_id FROM group_members
      WHERE user_id = (
        SELECT id FROM users WHERE auth_id = auth.uid()
      )
    )
  );
```

全テーブルに対して同様のグループベースRLSポリシーを適用する。

---

# 3. API設計 (tRPC)

## 3.1 ルーター構成

```typescript
// packages/api/src/routers/index.ts

export const appRouter = router({
  auth:       authRouter,
  user:       userRouter,
  group:      groupRouter,
  ingredient: ingredientRouter,
  recipe:     recipeRouter,
  history:    historyRouter,
  shopping:   shoppingRouter,
});
```

## 3.2 エンドポイント一覧

### auth — 認証

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `auth.signUp` | mutation | メール/パスワードでアカウント作成 |
| `auth.signIn` | mutation | ログイン（メール or ソーシャル） |
| `auth.signOut` | mutation | ログアウト |
| `auth.refreshToken` | mutation | トークンリフレッシュ |

### user — ユーザー

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `user.me` | query | 自分のプロフィール取得 |
| `user.update` | mutation | ニックネーム・アバター・locale更新 |
| `user.updateFcmToken` | mutation | FCMトークン更新 |
| `user.getRestrictions` | query | アレルギー・苦手食材一覧取得 |
| `user.addRestriction` | mutation | アレルギー・苦手食材追加 |
| `user.removeRestriction` | mutation | アレルギー・苦手食材削除 |

### group — グループ

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `group.create` | mutation | グループ作成（招待コード自動生成） |
| `group.join` | mutation | 招待コードでグループ参加 |
| `group.leave` | mutation | グループ脱退 |
| `group.getMembers` | query | メンバー一覧取得（各自の制限情報含む） |
| `group.removeMember` | mutation | メンバー削除（ownerのみ） |
| `group.regenerateInviteCode` | mutation | 招待コード再生成 |

### ingredient — 食材管理

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `ingredient.list` | query | グループの食材一覧取得（カテゴリ・期限ソート可） |
| `ingredient.create` | mutation | 食材登録 |
| `ingredient.update` | mutation | 食材編集 |
| `ingredient.delete` | mutation | 食材削除 |
| `ingredient.getExpiringSoon` | query | 期限3日以内の食材一覧 |

### recipe — レシピ提案

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `recipe.suggest` | subscription | AIレシピ生成（ストリーミング） |
| `recipe.get` | query | レシピ詳細取得 |
| `recipe.list` | query | グループのレシピ一覧 |
| `recipe.getMissing` | query | レシピに不足している食材リスト取得 |

### history — 調理履歴

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `history.markCooked` | mutation | レシピを調理済みとして記録 |
| `history.list` | query | 調理履歴一覧（日付降順） |
| `history.toggleFavorite` | mutation | お気に入りON/OFF切替 |
| `history.getFavorites` | query | お気に入りレシピ一覧 |

### shopping — 買い物リスト

| プロシージャ | 種別 | 説明 |
|---|---|---|
| `shopping.list` | query | 買い物リスト取得 |
| `shopping.addFromRecipe` | mutation | レシピの不足食材を一括追加 |
| `shopping.addManual` | mutation | 手動でアイテム追加 |
| `shopping.togglePurchased` | mutation | 購入済みチェック切替 |
| `shopping.remove` | mutation | アイテム削除 |
| `shopping.clear` | mutation | 購入済みアイテム一括削除 |

## 3.3 入出力型の例

```typescript
// recipe.suggest の入力型
type SuggestInput = {
  groupId: string;
  mealType: "breakfast" | "lunch" | "dinner" | "snack";
  servings: number;          // 何人分
  excludeRecipeIds?: string[]; // 除外するレシピ（再提案時に使用）
};

// recipe.suggest のストリーミング出力型（チャンクごと）
type SuggestChunk =
  | { type: "title"; text: string }
  | { type: "description"; text: string }
  | { type: "ingredient"; name: string; quantity: string; unit: string }
  | { type: "step"; index: number; text: string }
  | { type: "cookingTime"; minutes: number }
  | { type: "done"; recipeId: string };
```

---

# 4. AIレシピ生成設計

## 4.1 処理フロー

```
リクエスト受信
    │
    ▼
┌─────────────────────────┐
│ 1. コンテキスト収集      │
│  - 冷蔵庫の食材一覧     │
│  - 各食材の賞味期限      │
│  - グループ全員の制限    │
│  - 直近14日の調理履歴    │
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 2. プロンプト組み立て    │
│  - システムプロンプト    │
│  - 食材リスト（期限順） │
│  - 制約条件              │
│  - 出力フォーマット指定  │
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 3. Gemini API呼び出し   │
│  - ストリーミングで取得  │
│  - JSON形式で応答       │
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 4. パース & DB保存       │
│  - ストリーミング中に    │
│    チャンクをクライアント│
│    へ逐次送信            │
│  - 完了後にDB保存        │
└────────────┬────────────┘
             ▼
┌─────────────────────────┐
│ 5. 不足食材算出          │
│  - レシピ食材 - 冷蔵庫   │
│  - 結果をクライアントへ  │
└─────────────────────────┘
```

## 4.2 プロンプト設計

```typescript
function buildPrompt(context: RecipeContext): string {
  return `
あなたは家庭料理の専門家です。以下の条件に基づいてレシピを1つ提案してください。

## 冷蔵庫の食材（賞味期限が近い順）
${context.ingredients
  .sort((a, b) => a.expiryDate - b.expiryDate)
  .map(i => {
    const daysLeft = diffDays(i.expiryDate, today);
    const warn = daysLeft <= 3 ? " ⚠️期限迫" : "";
    return `- ${i.name}（${i.quantity}${i.unit}）期限: ${i.expiryDate}${warn}`;
  })
  .join("\n")}

## 制約条件
- 食事タイプ: ${context.mealType}
- 人数: ${context.servings}人分
- 以下の食材は絶対に使用禁止（アレルギー）: ${context.allergies.join(", ") || "なし"}
- 以下の食材はできるだけ避ける（苦手）: ${context.dislikes.join(", ") || "なし"}
- 賞味期限が近い食材（⚠️マーク付き）を優先的に使ってください
- 以下の料理は直近で作ったので避けてください:
${context.recentRecipes.map(r => `  - ${r.title}（${r.cookedAt}）`).join("\n") || "  なし"}

## 出力形式
以下のJSON形式のみで応答してください。説明文や装飾は不要です。
{
  "title": "料理名",
  "description": "料理の簡単な説明（1-2文）",
  "ingredients": [
    { "name": "食材名", "quantity": "数量", "unit": "単位" }
  ],
  "steps": ["手順1", "手順2", ...],
  "cookingTimeMin": 調理時間（分）
}
`.trim();
}
```

## 4.3 ストリーミング実装方針

```typescript
// tRPC subscription でストリーミングを実装
recipe.suggest = t.procedure
  .input(suggestInputSchema)
  .subscription(async function* ({ input, ctx }) {
    const context = await buildRecipeContext(input, ctx);
    const prompt = buildPrompt(context);

    const stream = await gemini.generateContentStream({
      contents: [{ role: "user", parts: [{ text: prompt }] }],
    });

    let fullText = "";

    for await (const chunk of stream) {
      const text = chunk.text();
      fullText += text;
      yield { type: "chunk" as const, text };
    }

    // 完了後にJSONパース → DB保存
    const recipe = JSON.parse(fullText);
    const saved = await saveRecipe(recipe, input);

    yield { type: "done" as const, recipeId: saved.id };
  });
```

## 4.4 重複回避ロジック

直近14日間の調理履歴を取得し、以下のルールでフィルタリングする。

| 条件 | 処理 |
|---|---|
| 同一料理名（完全一致） | プロンプトで明示的に除外指示 |
| 類似カテゴリの料理 | 直近3日以内に同カテゴリがあれば避けるよう指示 |
| 再提案リクエスト | `excludeRecipeIds`で前回提案を除外 |

## 4.5 賞味期限優先ロジック

食材リストをプロンプトに渡す際、賞味期限の昇順でソートし、期限が3日以内の食材には `⚠️期限迫` マークを付与してAIの注意を促す。

---

# 5. リアルタイム同期設計

## 5.1 Supabase Realtime 購読対象

| テーブル | イベント | 用途 |
|---|---|---|
| `ingredients` | INSERT / UPDATE / DELETE | 食材一覧のリアルタイム反映 |
| `shopping_items` | INSERT / UPDATE / DELETE | 買い物リストの同期 |
| `cooking_histories` | INSERT / UPDATE | 調理履歴の共有 |

## 5.2 クライアント側実装方針

```typescript
// React Nativeでの購読例
const channel = supabase
  .channel(`group:${groupId}`)
  .on(
    "postgres_changes",
    {
      event: "*",
      schema: "public",
      table: "ingredients",
      filter: `group_id=eq.${groupId}`,
    },
    (payload) => {
      // Zustandストアを更新
      ingredientStore.handleRealtimeEvent(payload);
    }
  )
  .subscribe();
```

---

# 6. プッシュ通知設計

## 6.1 通知種別

| 通知種別 | トリガー | タイミング |
|---|---|---|
| 賞味期限アラート | Supabase Edge Functions (Cron) | 毎朝9:00 JST |
| グループ招待 | APIサーバー | 招待リンク生成時 |
| 買い物リスト更新 | APIサーバー | メンバーがリスト変更時 |

## 6.2 賞味期限アラートのCron処理

```
Supabase Edge Function (Cron: 0 0 * * * = 毎日 00:00 UTC = 09:00 JST)
    │
    ▼
1. 全グループの食材をスキャン
2. expiry_date が今日から3日以内の食材を抽出
3. 該当グループのメンバー全員のfcm_tokenを取得
4. FCMで通知送信
    │
    ▼
通知内容例:
  title: "賞味期限アラート"
  body:  "鶏もも肉（明日まで）、牛乳（3日後）の期限が迫っています"
```

---

# 7. 認証フロー

## 7.1 サポートする認証方式

| 方式 | プロバイダ |
|---|---|
| メール/パスワード | Supabase Auth |
| Google | Supabase Auth + Google OAuth |
| Apple | Supabase Auth + Apple Sign In |

## 7.2 認証フロー

```
React Native App
    │
    ▼  Supabase Auth SDK
┌──────────────────────┐
│ サインアップ/ログイン │
│ (メール or OAuth)     │
└────────┬─────────────┘
         │ JWT (access_token + refresh_token)
         ▼
┌──────────────────────┐
│ tRPC リクエスト       │
│ Authorization:        │
│ Bearer <JWT>          │
└────────┬─────────────┘
         │
         ▼
┌──────────────────────────────┐
│ Fastify Middleware            │
│ 1. JWTからauth.uid()を取得    │
│ 2. usersテーブルでuser_id特定  │
│ 3. tRPC contextにuserを注入   │
└──────────────────────────────┘
```

---

# 8. 多言語対応 (i18n)

## 8.1 対応言語

| 言語 | コード | 初期リリース |
|---|---|---|
| 日本語 | `ja` | 対応 |
| 英語 | `en` | 対応 |

## 8.2 実装方針

| 対象 | 方式 |
|---|---|
| UIテキスト | i18next のリソースファイル (`ja.json`, `en.json`) |
| AIレシピ生成 | ユーザーのlocale設定に応じてプロンプト言語を切替 |
| プッシュ通知 | 受信者のlocaleに応じた通知文面を生成 |
| 食材カテゴリ | Enumのラベルをi18nリソースで管理 |

## 8.3 リソースファイル例

```json
// i18n/ja.json
{
  "home": {
    "title": "今日のレシピ",
    "expiryAlert": "{{count}}件の食材の期限が迫っています",
    "suggest": "レシピを提案"
  },
  "ingredient": {
    "category": {
      "vegetable": "野菜",
      "meat": "肉",
      "fish": "魚介",
      "dairy": "乳製品"
    }
  }
}
```

---

# 9. 画面遷移図

```
                    ┌──────────┐
                    │スプラッシュ│
                    └─────┬────┘
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
       ┌────────────┐         ┌────────────┐
       │  ログイン   │         │サインアップ │
       └──────┬─────┘         └──────┬─────┘
              │                      │
              └──────────┬───────────┘
                         ▼
              ┌─────────────────────┐
              │ グループ選択/作成    │
              │ (初回のみ)          │
              └─────────┬───────────┘
                        ▼
        ┌───────── Tab Navigation ─────────┐
        │                                   │
   ┌────┴────┐ ┌────────┐ ┌──────┐ ┌──────┴──┐
   │ ホーム   │ │冷蔵庫  │ │買い物│ │設定     │
   │         │ │管理    │ │リスト│ │         │
   └────┬────┘ └───┬────┘ └──┬───┘ └────┬────┘
        │          │         │          │
        ▼          ▼         │     ┌────┴─────┐
   ┌─────────┐ ┌────────┐   │     ▼          ▼
   │レシピ   │ │食材    │   │ ┌────────┐ ┌────────┐
   │詳細     │ │登録    │   │ │プロフ  │ │グループ│
   │(ストリ  │ │/編集   │   │ │ィール  │ │設定    │
   │ーミング)│ └────────┘   │ └────────┘ └────────┘
   └────┬────┘              │
        │                   │
        ▼                   │
   ┌─────────┐              │
   │調理履歴 │◄─────────────┘
   └─────────┘
```

---

# 10. エラーハンドリング方針

## 10.1 エラーコード体系

| コード範囲 | カテゴリ | 例 |
|---|---|---|
| `AUTH_xxx` | 認証エラー | `AUTH_EXPIRED`, `AUTH_INVALID` |
| `GROUP_xxx` | グループエラー | `GROUP_NOT_FOUND`, `GROUP_FULL` |
| `INGREDIENT_xxx` | 食材エラー | `INGREDIENT_DUPLICATE` |
| `RECIPE_xxx` | レシピエラー | `RECIPE_GENERATION_FAILED` |
| `NETWORK_xxx` | 通信エラー | `NETWORK_TIMEOUT` |

## 10.2 AI生成のリトライ戦略

| 失敗種別 | リトライ回数 | 間隔 | フォールバック |
|---|---|---|---|
| APIタイムアウト | 最大2回 | 2秒 → 4秒 | エラー表示 + 再試行ボタン |
| 不正JSON応答 | 最大1回 | 即時 | プロンプト修正して再リクエスト |
| レート制限 | 0回 | - | 「しばらくお待ちください」表示 |

---

# 11. セキュリティ設計

| 項目 | 方針 |
|---|---|
| 認証トークン | Supabase JWTをHTTPS経由で送信。Secure Storageに保存 |
| APIアクセス制御 | 全tRPCプロシージャに認証ミドルウェアを適用 |
| データアクセス | RLSにより同一グループメンバーのみデータアクセス可 |
| アレルギー情報 | DB上はプレーンテキストだがRLSで本人+同グループのみ閲覧可 |
| 招待コード | 20文字のランダム英数字。再生成可能 |
| APIキー管理 | Gemini API Key, FCM Key等はサーバー側環境変数で管理。クライアントに露出しない |

---

# 12. パフォーマンス目標

| 指標 | 目標値 | 計測方法 |
|---|---|---|
| AI生成の初回チャンク表示 | 2秒以内 | ストリーミング開始までの時間 |
| AI生成の全体完了 | 10秒以内 | 全チャンク受信までの時間 |
| 食材一覧取得 | 500ms以内 | API応答時間 |
| リアルタイム同期反映 | 3秒以内 | DB更新から他端末反映まで |
| アプリ起動時間 | 3秒以内 | スプラッシュ表示からホーム画面まで |
