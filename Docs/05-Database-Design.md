# Database Design

## 1. Platform Choice
**Supabase Free Tier** (or Neon free tier as alternative) — PostgreSQL 15+ with the
`pgvector`, `pg_trgm` (fuzzy matching) and `uuid-ossp` extensions enabled. Free tier
gives ~500MB–1GB storage, sufficient for MVP catalog + embeddings (a few thousand
MediaItems with 4 embedding types each fits comfortably under 1536-dim vectors).

## 2. Schema Overview
```
users
media_items
media_types (lookup)
people
genres
themes
media_people            -- media_id, person_id, role (director/actor/author/artist)
media_genres            -- media_id, genre_id
media_relationships      -- source_media_id, target_media_id, relationship_type

user_media               -- user's library entry
user_ratings
user_reviews
user_notes
user_tags

collections
collection_items

consumption_events
watch_history
reading_progress
listening_history

external_sources
external_identifiers

embeddings
ai_interactions
recommendations
taste_profiles
```

## 3. Core Tables (DDL excerpt)
```sql
create extension if not exists vector;
create extension if not exists pg_trgm;
create extension if not exists "uuid-ossp";

create table media_items (
  id uuid primary key default uuid_generate_v4(),
  media_type text not null references media_types(code),
  canonical_title text not null,
  alternative_titles text[] default '{}',
  description text,
  release_date date,
  release_year_raw text,           -- preserves imprecise source data (e.g. "1965")
  runtime_minutes int,
  metadata_version int not null default 1,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index idx_media_items_title_trgm on media_items using gin (canonical_title gin_trgm_ops);
create index idx_media_items_fts on media_items using gin (to_tsvector('english', coalesce(canonical_title,'') || ' ' || coalesce(description,'')));

create table user_media (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid not null references users(id) on delete cascade,
  media_id uuid not null references media_items(id) on delete cascade,
  status text not null default 'WANT_TO_CONSUME',
  favorite boolean not null default false,
  started_at timestamptz,
  completed_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (user_id, media_id)
);
create index idx_user_media_user on user_media (user_id);

create table embeddings (
  id uuid primary key default uuid_generate_v4(),
  user_id uuid references users(id) on delete cascade,  -- null for public/global embeddings
  media_id uuid references media_items(id) on delete cascade,
  embedding_type text not null,      -- metadata | semantic_summary | user_interaction | collection
  embedding vector(768) not null,    -- dims match chosen free embedding model
  metadata jsonb default '{}',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
create index idx_embeddings_ivfflat on embeddings using ivfflat (embedding vector_cosine_ops) with (lists = 100);
create index idx_embeddings_user on embeddings (user_id);

create table media_relationships (
  id uuid primary key default uuid_generate_v4(),
  source_media_id uuid not null references media_items(id) on delete cascade,
  target_media_id uuid not null references media_items(id) on delete cascade,
  relationship_type text not null,   -- directed_by | based_on | similar_to | shares_theme | ...
  confidence numeric default 1.0,
  created_at timestamptz not null default now()
);
create index idx_relationships_source on media_relationships (source_media_id, relationship_type);

create table external_identifiers (
  id uuid primary key default uuid_generate_v4(),
  media_id uuid not null references media_items(id) on delete cascade,
  provider text not null,             -- tmdb | open_library | spotify | musicbrainz
  external_id text not null,
  raw_payload jsonb,
  retrieved_at timestamptz not null default now(),
  unique (provider, external_id)
);
```

## 4. Row-Level Security (Tenant Isolation)
Supabase/Postgres RLS is enabled on every user-owned table:
```sql
alter table user_media enable row level security;
create policy user_media_isolation on user_media
  using (user_id = auth.uid());

alter table embeddings enable row level security;
create policy embeddings_isolation on embeddings
  using (user_id is null or user_id = auth.uid());
```
This provides **defense-in-depth**: even if application-layer filtering has a bug,
the database itself refuses cross-tenant reads (detailed further in Security Design).

## 5. Global Catalog vs. Per-User Layer
- `media_items`, `people`, `genres`, `themes`, `media_relationships`,
  `external_identifiers`, public `embeddings` (embedding_type ∈ {metadata,
  semantic_summary}) → **shared, global**, one row serves all users.
- `user_media`, `user_ratings`, `user_reviews`, `user_notes`, `user_tags`,
  `collections`, `consumption_events`, private `embeddings` (embedding_type ∈
  {user_interaction, collection}) → **per-user, isolated**.

This keeps storage cost near-zero even as user count grows, since the catalog is
not duplicated (Product Vision §54).

## 6. Migrations
- **Alembic** manages schema migrations (free, no external dependency).
- Every migration is additive-first (new nullable columns/tables) to avoid downtime
  on the single free-tier Postgres instance.

## 7. Backups
Supabase free tier retains daily backups for 7 days automatically. Additionally, a
free weekly `pg_dump` GitHub Action job uploads an encrypted snapshot to a private
GitHub repo (or free-tier Cloudflare R2 bucket) as a secondary safety net.
