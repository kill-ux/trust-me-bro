# Technical Product Blueprint: Ephemeral Hyper-Local Map Platform

An **Ephemeral Hyper-Local Map** transforms a static geographic base layer into a live, self-cleaning spatial feed where user-generated pins expire automatically unless verified by nearby people. In addition to real-time spatial discovery, each active pin hosts a **lightweight, ephemeral micro-chat** so nearby users can ask quick questions directly to the person on-site (e.g., *"Are the moving boxes still dry?"* or *"How long is the street musician playing?"*) and receive immediate, detailed context—before the entire thread self-destructs with the pin.

---

## 1. Core Product Mechanics

To prevent map clutter, stale data, and permanent social media bloat, every pin and conversation operates on strict lifecycle rules:

* **Time-to-Live (TTL) Decay:** Users select a short lifespan at creation (**30 min**, **2 hours**, or **4 hours**). The client renders visual decay—pins gradually lose opacity or shrink as their remaining TTL drops below 20%.
* **Crowdsourced Heartbeat ("Still There?"):** When an active user enters a **150-meter geofence** around a pin, the UI prompts a single-tap verification:
  * **Yes (+30 min):** Extends the pin's TTL (capped at 6 hours total) and boosts its trust score.
  * **Gone (3 strikes):** Three independent "Gone" votes within 15 minutes immediately delete the pin, lock its micro-chat, and broadcast a removal event.
* **Proximity-Gated Creation:** Users can only drop pins within **100 meters** of their live GPS coordinates (preventing remote spam and fake alerts).
* **Ephemeral Pin Micro-Chat (Live On-Site Q&A):**
  * **Pin-Anchored Thread:** Every active pin includes a lightweight, temporary chat room tied strictly to that pin's lifecycle.
  * **On-Site Badge:** Messages posted by the pin creator—or any user whose live GPS is currently within **100 meters** of the pin—automatically display an **`On-Site`** verification badge so questioners know the answer comes from someone physically looking at the scene.
  * **Self-Destructing History:** Messages are stored exclusively in Redis (`LIST` or `STREAM`) with the exact same TTL as the parent pin. Once the pin expires or is voted "Gone," all chat messages vanish permanently.
  * **Anti-Noise Guardrails:** Short message limit (max **200 characters**), rate limit of **1 message per 5 seconds**, and maximum **50 messages** per pin thread to keep exchanges focused on quick, practical Q&A.
* **Structured Micro-Categories:**
  * **Free & Curb:** Moving boxes, sidewalk furniture, surplus goods.
  * **Live Culture:** Street musicians, outdoor games, skate sessions, pop-up art.
  * **Pop-Up Food & Markets:** Street food carts, flash markets, farmers' stands.
  * **Street Alerts:** Flooded intersections, blocked sidewalks, construction detours.

---

## 2. Hybrid Architecture: Laravel + Rust

Splitting responsibilities between **Laravel** and **Rust** gives you rapid MVP development and testing alongside ultra-low-latency spatial streaming and real-time chat:

```text
+-------------------------------------------------------------------+
|                     Client (Web / Mobile PWA)                     |
|         MapLibre GL JS + REST Client + WebSocket Client           |
+-----------------+-------------------------------+-----------------+
                  | HTTP / JSON                   | WebSocket (Geohash + Chat)
                  v                               v
+---------------------------------+ +-------------------------------+
|       Laravel API (PHP 8.3+)    | |     Rust Spatial Engine       |
| - Auth (Sanctum) & User Trust   | | - Axum + Tokio Async Runtime  |
| - Pin CRUD & Media Upload       | | - Live Viewport Pub/Sub       |
| - "Still There?" Voting Logic   | | - Ephemeral Pin Micro-Chat    |
| - PHPUnit / Pest Feature Tests  | | - Redis Keyspace TTL Watcher  |
+-----------------+---------------+ +---------------+---------------+
                  |                               |
                  +---------------+---------------+
                                  |
                  +---------------+---------------+
                  v                               v
+---------------------------------+ +-------------------------------+
|    Redis (Hot Spatial & Chat)   | |   PostgreSQL + PostGIS        |
| - GEOADD active pins            | | - Durable Pin Archive         |
| - Pin JSON + TTL auto-expiry    | | - User Accounts & Trust Score |
| - Chat message lists + TTL      | | - Spatial Analytics/Heatmaps  |
| - Pub/Sub bridge (Laravel->Rust)| |                               |
+---------------------------------+ +-------------------------------+
```

### Role Division
1. **Laravel (Control Plane & Testing Harness):**
   * Handles user registration/authentication (**Laravel Sanctum**), rate limiting, image uploads (EXIF stripping + WebP conversion), pin creation (`POST /api/pins`), and verification votes (`POST /api/pins/{id}/vote`).
   * Writes new pins to PostgreSQL/PostGIS and Redis, then publishes a lightweight JSON event to a **Redis Pub/Sub channel** (`events:pins`) so the Rust service immediately broadcasts it to connected map clients.
   * Provides **Pest / PHPUnit** HTTP feature tests to rapidly test pin creation, proximity validation, voting thresholds, and TTL extensions.
2. **Rust (`axum` + `tokio` Data Plane):**
   * Manages thousands of concurrent WebSocket connections with minimal RAM.
   * Serves ultra-fast viewport queries (`GET /rt/pins/nearby`) directly from **Redis `GEOSEARCH`** in under 20ms.
   * Powers the **Ephemeral Pin Micro-Chat** over WebSockets (`ws://.../ws`), validating GPS proximity for the `On-Site` badge, appending messages to Redis (`RPUSH chat:<pin_id>`), and syncing TTLs.
   * Subscribes to **Redis Keyspace Notifications** (`__keyevent@0__:expired`) to automatically purge expired pin IDs from `pins:active`, delete associated chat keys, and push `PIN_EXPIRED` events to active map viewports.

---

## 3. Recommended Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Map Renderer** | **MapLibre GL JS** (Web) / **MapLibre Native** | Open-source WebGL vector map engine with zero per-load licensing costs. |
| **Base Map Tiles** | **OpenFreeMap** or **Protomaps (PMTiles)** | Free/self-hosted OpenStreetMap vector tiles. |
| **Control API & Tests** | **Laravel 11+ (PHP 8.3)** + **Pest** | Auth, validation, media processing, voting rules, and automated API testing. |
| **Real-Time & Spatial Engine** | **Rust (`axum`, `tokio`, `redis-rs`, `geohash`)** | High-concurrency WebSockets for live map updates, `GEOSEARCH`, and micro-chat. |
| **Hot Memory Store** | **Redis 7+** | `GEO` spatial index, native key TTL expiration, chat message lists, and Pub/Sub bridge. |
| **Persistent Database** | **PostgreSQL 16 + PostGIS** | User trust scores, vote logs, and historical pin archive (chat is intentionally omitted). |

---

## 4. Data Model & Redis Key Design

### A. PostgreSQL + PostGIS Schema (Managed via Laravel Migrations)
```sql
CREATE EXTENSION IF NOT EXISTS postgis;

CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(32) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    trust_score INT NOT NULL DEFAULT 100,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE ephemeral_pins (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creator_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    category VARCHAR(32) NOT NULL,
    title VARCHAR(80) NOT NULL,
    description VARCHAR(240),
    media_url TEXT,
    geom GEOGRAPHY(Point, 4326) NOT NULL,
    geohash_cell VARCHAR(8) NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,
    confirm_count INT NOT NULL DEFAULT 0,
    gone_count INT NOT NULL DEFAULT 0,
    status VARCHAR(16) NOT NULL DEFAULT 'active' -- active | expired | removed
);

CREATE INDEX idx_pins_geom ON ephemeral_pins USING GIST (geom);
CREATE INDEX idx_pins_active_cell ON ephemeral_pins (geohash_cell, status) WHERE status = 'active';

CREATE TABLE pin_votes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pin_id UUID NOT NULL REFERENCES ephemeral_pins(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    vote_type VARCHAR(10) NOT NULL, -- 'still_here' | 'gone'
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (pin_id, user_id)
);
```

### B. Redis Hot Keys (Shared by Laravel & Rust)
* **`pins:active` (`GEO` Set):** Stores `<lon> <lat> <pin_id>` for all currently live pins.
* **`pin:<pin_id>` (`STRING` / JSON with `EX <ttl>`):** Stores serialized pin metadata (`title`, `category`, `creator_id`, `expires_at`, `confirm_count`). When this key expires, Redis triggers expiration cleanup.
* **`chat:<pin_id>` (`LIST` with `EX <ttl>`):** Stores JSON chat messages (`id`, `user_id`, `username`, `text`, `is_on_site`, `created_at`). Capped at 50 items via `LTRIM chat:<pin_id> -50 -1`, and its TTL is updated via `EXPIREAT` whenever a pin's lifespan is extended.
* **`events:pins` (`PUB/SUB` Channel):** Bridge where Laravel publishes `PIN_CREATED`, `PIN_EXTENDED`, and `PIN_REMOVED` payloads for Rust to fan out to WebSocket subscribers.

---

## 5. Real-Time Viewport & Micro-Chat Protocol (Rust WebSockets)

To avoid broadcasting global traffic to every user, Rust partitions real-time channels using **Precision-5 Geohash cells (~4.9 km × 4.9 km)** and **Pin Chat rooms**:

### Client-to-Server Messages
```json
// 1. Subscribe to visible map cells as user pans/zooms
{
  "type": "SUBSCRIBE_CELLS",
  "cells": ["ey57k", "ey57m", "ey57s", "ey57t"]
}

// 2. Open a pin's detail sheet and join its live Q&A chat
{
  "type": "JOIN_PIN_CHAT",
  "pin_id": "550e8400-e29b-41d4-a716-446655440000"
}

// 3. Send a quick question or on-site reply
{
  "type": "SEND_CHAT_MESSAGE",
  "pin_id": "550e8400-e29b-41d4-a716-446655440000",
  "text": "Are there still large boxes left?",
  "user_lat": 34.6814,
  "user_lon": -1.9086
}
```

### Server-to-Client Messages
* **`PIN_CREATED` / `PIN_UPDATED` / `PIN_EXPIRED`:** Pushed only to sockets subscribed to the pin's Geohash cell.
* **`CHAT_HISTORY`:** Sent immediately upon `JOIN_PIN_CHAT` with the active Redis `LIST` messages.
* **`CHAT_MESSAGE`:** Broadcast to all users currently viewing that pin's detail sheet, including `"is_on_site": true` if Rust verifies the sender is the creator or within 100m of the pin's coordinates.

---

## 6. Anti-Spam, Privacy & Safety Guardrails

* **100m Creation Geofence:** Laravel rejects `POST /api/pins` if the Haversine distance between the user's reported GPS and the pin coordinate exceeds 100 meters.
* **Ephemeral Chat Privacy:** Because chat threads never touch PostgreSQL and expire automatically in Redis, users can ask quick logistical questions without leaving permanent public comment histories tied to their identity.
* **EXIF Stripping & Auto-Deleting Media:** Laravel strips all GPS/camera EXIF metadata on upload, converts images to WebP (max 1080px), and stores them in an S3-compatible bucket (MinIO or Cloudflare R2) with a **24-hour object lifecycle deletion rule**.
* **Rate Limiting & Shadow Moderation:**
  * Max **3 active pins** per user at any time.
  * Max **1 chat message every 5 seconds** (enforced in Rust via Redis `SET NX EX 5`).
  * Accounts whose pins repeatedly receive 3 rapid "Gone" votes have their `trust_score` reduced, limiting their pin visibility until verified by higher-trust neighbors.

---

## 7. Phased Build & Testing Roadmap

| Phase | Stack Focus | Deliverables |
| :--- | :--- | :--- |
| **Phase 1: Laravel API & Test Suite** | **Laravel + PostGIS + Redis** | Build migrations, Sanctum auth, `POST /api/pins`, `POST /api/pins/{id}/vote`, Redis Pub/Sub publisher, and comprehensive **Pest** tests for geofencing, voting, and TTL extensions. |
| **Phase 2: Rust Spatial & Chat Daemon** | **Rust (`axum` + `tokio`)** | Build `GET /rt/pins/nearby` (`GEOSEARCH`), WebSocket Geohash cell subscriptions, Redis keyspace expiration listener, and the pin-anchored `JOIN_PIN_CHAT` / `SEND_CHAT_MESSAGE` engine. |
| **Phase 3: Interactive Map Frontend** | **MapLibre GL JS (PWA)** | Build vector map interface with fading TTL pin markers, category filter pills, one-tap pin creation, 150m *"Still there?"* prompt, and slide-up Q&A micro-chat drawer. |
| **Phase 4: Hardening & Field Testing** | **Docker Compose + Load Test** | Containerize Laravel, Rust, Redis, and PostGIS; run WebSocket load tests for concurrent viewport pans and chat bursts; tune trust scores and rate limits. |