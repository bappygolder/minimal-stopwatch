# Schema — [Project Name]

**Last updated**: [date]

---

## Tables

### [table_name]

| Column | Type | Notes |
|---|---|---|
| `id` | `uuid` | Primary key, default `gen_random_uuid()` |
| `user_id` | `uuid` | FK → `auth.users.id` |
| `created_at` | `timestamptz` | Default `now()` |

**RLS**: Enabled — users can only access their own rows.

---

## Enums

<!-- List any custom Postgres enums -->

---

## Key Relationships

```
auth.users
└── [table_name]  (1:many)
```

---

## Supabase Usage

- **Browser client**: always use `lib/supabase/client.ts` (createBrowserClient)
- **Server**: always use `lib/supabase/server.ts` (createServerClient + cookies)
- Never create a Supabase client inline — always import from lib/
- After schema changes: `supabase gen types typescript --local > lib/supabase/types.ts`
