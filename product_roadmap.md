# Solia Escrow — Product Roadmap (Phased)

This document captures the phased rollout plan for **Solia Escrow**. It is escrow‑focused, minimal, and production‑oriented. No social fluff.

---

## Progress (Live)

### ✅ Done
- Profile model extended (username, display name, avatar, totals, avg release time)
- Username rules + 30‑day cooldown
- Secure profile update with wallet signature + Admin SDK
- Username availability check (debounced)
- Profile Settings UI (premium, wallet‑connected)
- Copy address actions in trade cards
- Avatar upload (small size, verified via signature)
- Add “Joined date” on profile surface
- Username + avatar shown on trade cards
- Signature flow added for sensitive trade actions (accept, dispute, trade log)

### ✅ Phase 2 — Completed
- Seller payment methods profile (Bank/Wise/Payoneer)
- Secure update (wallet signature + Admin SDK)
- Visibility enforced after trade acceptance (buyer view in My Trades)
- Bank payment method validation (required fields)
- Auto‑fill seller “Set Payment Details” from saved methods
- Hide payment methods section until user has trade history

### ✅ Phase 3 — Implemented
- Chat message filter blocks phone numbers + external links
- Display name validation blocks links + phone numbers
- Payment instruction filtering (no links / phone numbers)
- Auto-flag warnings on blocked attempts
- Admin flagged user review list + freeze/unfreeze actions

### ✅ Phase 3 — Completed
- Warning thresholds (auto‑freeze after N flags)
- Server‑side log entry for each flag event
- Tighten chat presence writes to trade participants (optional)

### ⏳ Phase 4 — Admin Tools (Remaining)
- None

### ✅ Phase 4 — Implemented
- Admin “User Profile” section with search (username + wallet) and trade stats
- Verify/Unverify users tab with search (username + wallet)
  - Infinite scroll + pagination
  - Copy trade IDs
  - Freeze status + tier/reputation + recent trades
  - Verify eligibility + shortcut action in user list
  - Audit log entry on verification changes
  - Configurable verification thresholds in admin settings
  - Profile side panel in Verify/Unverify tab
  - Verified badge on user identity (Browse/My Trades/History)
  - Audit log filter for verification actions

### ✅ Cross‑cutting (UX)
- Require username + display name before creating a trade
- Admin banner system standardized across admin pages
- Admin auth token auto-refresh (silent) for all admin API calls
- Trade value limit UI hardened (no “Unknown” placeholders)

### 🚧 Phase 5 — In Progress (Analytics)
- Server-side event logging for trade and moderation events ✅
- Admin dashboard analytics viewer ✅
- CSV export for analytics events ✅
- Backfill tool + event counters ✅
- Event timestamps (UTC + relative) ✅
- Duration between stages (accepted after created, released after accepted) ✅
- Status badge colors ✅
- Summary KPI boxes (total trades, completion rate, dispute rate, avg release time) ✅
- Human-readable amounts in analytics ✅
- CSV includes raw timestamp + formatted amount ✅

### ✅ Phase 6 — Brand + Landing (Implemented)
- Crypto-native, investor-serious landing copy and tone
- Escrow console refinement and trust section upgrades
- CTA copy aligned with on-chain escrow positioning
- P2P marketplace + on-chain escrow messaging aligned to product model
- Public landing metrics summary (from analytics logs)

### ✅ Phase 7 — Iconography + Visual System Polish (Implemented)
- Strategic icon placements (hero label, CTAs, badges, console, steps, feature cards, KPIs)
- Consistent outline icon set and color discipline
- Keep headline clean, avoid over-decoration
- Admin tools: dedupe duplicate analytics events (immediate delete)
- Admin tools: clear backfilled events (dry run + confirm delete)
- Buy offer page redesign (ultra-clean layout + live summary)
- Wallet UI flicker guard (mount placeholder for connect button)

---

## Phase 1 — MVP (Profile + Trust Core)

### Profile Model (Minimal)
- `wallet_address` (primary key)
- `username` (unique)
- `avatar_url` (optional)
- `created_at`
- `total_trades`
- `successful_trades`
- `disputes_lost`
- `disputes_won`
- `total_volume`
- `avg_release_time`
- `verification_flag` (optional later)

### Username Logic
- Unique
- 3–20 characters
- No impersonation allowed
- Linked to wallet permanently
- Change limit: once every 30 days
- Wallet remains ultimate authority

### Public Profile (Alias Layer)
- Username (optional at first, recommended)
- Avatar (optional)
- Display name (optional)
- Wallet address hidden by default
- Show “Copy address” button instead
- Joined date auto‑shown

Why: Human‑readable identity without exposing full wallets everywhere.

---

## Phase 2 — Payment Rails (Seller‑Only)

### Seller Payment Methods (Rail Layer)
Only for users who create **sell orders**:
- Bank Transfer (Local)
  - Bank name
  - Account number
  - Account name
  - Reference instructions
- Wise
  - Wise tag/email
  - Instructions
- Payoneer
  - Email
  - Instructions

Visibility rule: **only shown after trade is accepted** (not in browse).

Why: Prevent scraping + reduce scam vectors.

---

## Phase 3 — Privacy + Safety Controls

### Safety Rules (Required)
- No bank details visible before accept
- No phone numbers
- No external links in profile
- No bio field (too risky for scams)
- Chat filter for phone/telegram/whatsapp links → warning or block

---

## Phase 4 — Admin Tools

### Admin “User Profile” Section
- View user reputation + tier
- View active trades + recent trade IDs
- View frozen status
- Verify eligibility indicator + shortcut verify action

### Verify/Unverify Tab
- Eligibility display (rep + trades)
- Auto-load users (recent or all)
- Pagination / load more

---

## Explicitly Skipped (For Now)
- Social feed / followers
- Long bio / links
- “Verified KYC” badge
- Public bank details


## Phase 5 — Analytics (Backend)

Add server-side event logging for:
- `trade_created`
- `trade_accepted`
- `trade_cancelled`
- `trade_completed`
- `trade_disputed`
- `trade_released`
- `chat_flag_triggered`
- `user_auto_frozen`

Each entry should store:
- `trade_id`
- `seller_wallet`
- `buyer_wallet`
- `timestamp`
- `action`
- `amount`
- `market_type` (TON / TRON / etc)
- `user_tier` (verified or not)



If you want, I can also tweak line breaks for the hero paragraph to keep it punchy on desktop while not bloating mobile.
