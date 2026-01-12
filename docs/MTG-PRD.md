# Product Requirements Document (PRD)
## MTG Commander Deck Builder with AI Assistant

**Document Version**: 1.0  
**Last Updated**: January 2026  
**Status**: In Development  
**Target Release**: Q2 2026

---

## 1. Executive Summary

**MTG Commander Deck Builder** is a web application designed to help Magic: The Gathering players construct competitive and budget-friendly Commander decks. The platform combines powerful card filtering, deck analysis tools, and an intelligent AI assistant to support both beginner and veteran players in deck building decisions.

### Problem Statement
- **For New Players**: Building a Commander deck is overwhelming—understanding the format rules, card legality, mana curves, and synergies requires significant research
- **For Veterans**: Finding obscure card recommendations and combo interactions manually is time-consuming
- **For All Players**: Current deck building tools lack contextual AI guidance that respects player expertise levels

### Solution
A full-featured deck builder webapp with:
- Advanced card filtering and search
- Real-time deck statistics and validation
- AI sideboard for contextual guidance (beginner-focused, but valuable for all)
- Budget optimization features
- Commander legality enforcement

---

## 2. Target Users & Personas

### Persona 1: New Player (30% of user base)
**Name**: Alex (Age 22)  
**Background**: Learning Commander format, played casual Magic for 6 months  
**Goals**:
- Build a competitive Commander deck under $150
- Understand card synergies and mana curves
- Learn about format-specific rules and restrictions
**Pain Points**: Overwhelmed by card pool, uncertain about deck balance, unsure what questions to ask

**Success Metrics**:
- Completes first deck within 30 minutes
- Uses AI chat 5+ times during deck building
- Successfully validates deck (zero legality errors)

---

### Persona 2: Casual Player (40% of user base)
**Name**: Jordan (Age 28)  
**Background**: Plays Commander casually with friends, moderate rule knowledge  
**Goals**:
- Build thematic, fun decks quickly
- Find budget alternatives to expensive staples
- Get fresh deck ideas
**Pain Points**: Doesn't want to spend hours researching, occasionally needs format clarification

**Success Metrics**:
- Builds 2-3 decks per month
- Uses filters effectively to narrow card options
- Rates AI suggestions positively

---

### Persona 3: Veteran Player (30% of user base)
**Name**: Sam (Age 35)  
**Background**: Competitive Commander player, deep format knowledge, multiple deck archetypes  
**Goals**:
- Quickly find obscure synergies and combo pieces
- Optimize existing decks efficiently
- Test new metas and deck concepts
**Pain Points**: Doesn't want basic recommendations, needs deep format knowledge

**Success Metrics**:
- Uses advanced search filters frequently
- Occasionally uses AI for obscure interaction verification
- Shares decks with community

---

## 3. Product Goals & Objectives

### Primary Goals (P1)
1. **Enable Deck Creation**: Users can build complete, legal Commander decks from card database
2. **Enforce Format Rules**: All generated decks comply with Commander format legality (singleton rule, color identity, banned list)
3. **Serve All Skill Levels**: Platform is equally useful for brand new and veteran players
4. **Intelligent AI Guidance**: Context-aware AI assistant provides value without interrupting experienced users

### Secondary Goals (P2)
5. **Community Features**: Users can share, discuss, and discover decks
6. **Performance Optimization**: Fast search and filtering with 10,000+ card database
7. **Budget Awareness**: Help players build decks within budget constraints
8. **Analytics**: Track user behavior and feature adoption

---

## 4. Feature Requirements

### 4.1 Core Features (MVP)

#### 4.1.1 Card Database & Search
**Requirement**: Access Scryfall API to provide searchable database of all legal MTG cards

**Functional Requirements**:
- Display 10,000+ Commander-legal cards
- Search by: name, card type, color, mana cost, text content
- Filter by: format legality, creature type, ability keywords, CMC range, price range
- Real-time search results (< 500ms response time)
- Card detail view with: mana cost, type line, rules text, flavor text, legality, price, image

**Acceptance Criteria**:
- [ ] Search returns results within 500ms
- [ ] All search filters work independently and in combination
- [ ] Filter combinations (e.g., "Red creatures under $5, CMC < 4") produce correct results
- [ ] Card details display accurately from Scryfall API

---

#### 4.1.2 Deck Builder Interface
**Requirement**: Intuitive drag-and-drop or list-based interface to build 100-card Commander decks

**Functional Requirements**:
- Add/remove cards from deck (with quantity controls for non-legendary creatures)
- Validate singleton rule in real-time (flag duplicate cards except basic lands, specific exceptions like tutors)
- Enforce 100-card minimum
- Support Commander selection (legendary creature or planeswalker)
- Save deck locally and optionally to cloud
- Export deck in multiple formats (plaintext list, MTG Arena format, TappedOut link)
- Undo/redo functionality

**Acceptance Criteria**:
- [ ] Users can add cards and see instant validation feedback
- [ ] Singleton violations are immediately flagged
- [ ] Decks can be saved/loaded without data loss
- [ ] Export formats match community standards

---

#### 4.1.3 Deck Statistics & Analysis
**Requirement**: Real-time analytics to help players optimize deck composition

**Functional Requirements**:
- **Mana Curve Chart**: Visual distribution of cards by converted mana cost (CMC)
- **Color Distribution**: Pie chart showing mana color breakdown
- **Card Type Distribution**: Breakdown by creature/spell/land/artifact types
- **Mana Ramp Analysis**: Identify mana acceleration cards and ramp turns
- **Card Draw Analysis**: Identify card draw/tutoring efficiency
- **CMC Average**: Mean converted mana cost of spells
- **Land Count Recommendation**: Suggest optimal land count (default 35-40)
- **Color Balance Analysis**: Warn if colors are heavily skewed

**Display Format**: 
- Dashboard-style cards with key metrics
- Visual charts using Chart.js or similar
- Warnings for suboptimal configurations (e.g., "Only 2 creatures with CMC < 3, may struggle early game")

**Acceptance Criteria**:
- [ ] All statistics update in real-time as cards are added/removed
- [ ] Charts render correctly with 10-100 cards
- [ ] Warnings are accurate and actionable

---

#### 4.1.4 Commander Legality Checker
**Requirement**: Validate deck legality against official Commander format rules

**Functional Requirements**:
- Check singleton rule (max 1 of each card, except basic lands)
- Enforce color identity rule (cards in deck must match Commander's color identity)
- Verify card legality in Commander format (check banned list from Scryfall API)
- Flag illegal card combinations
- Provide clear error messages with suggested fixes
- Display validation status: "Legal" (green), "Warnings" (yellow), "Illegal" (red)

**Rules Enforced**:
- 100 cards exactly (including Commander)
- Singleton rule (basic lands exempted)
- Color identity matching Commander
- Banned list compliance
- Minimum 1 creature for viable gameplay (warning only)

**Acceptance Criteria**:
- [ ] All banned cards are correctly identified
- [ ] Color identity violations are caught for all cases
- [ ] Validation happens in < 100ms
- [ ] Users understand error messages clearly

---

#### 4.1.5 Card Combo Finder
**Requirement**: Help users identify card synergies and combo pieces based on keywords and mechanics

**Functional Requirements**:
- Scan deck cards for common synergies (e.g., "Aristocrats" combos, "Token generation" + "sacrifice outlets")
- Suggest missing pieces for identified combos
- Highlight keyword interactions (e.g., "Landfall" + "Fetch lands")
- Tag cards with mechanic categories: ramp, draw, removal, combo-piece, etc.
- Show combo density score (% of deck participating in identified synergies)

**Synergy Categories**:
- Token generation + sacrifice outlets
- Card draw + creature count payoffs
- Landfall + fetch lands / land ramp
- Aristocrats + sacrifice outlets
- Graveyard synergies + mill effects
- +1/+1 counters + proliferate

**Acceptance Criteria**:
- [ ] Identifies at least 80% of obvious synergies
- [ ] Suggests relevant combo pieces that fit mana curve
- [ ] Combo density score is meaningful and actionable

---

#### 4.1.6 Budget Deck Building
**Requirement**: Help players build competitive decks within budget constraints

**Functional Requirements**:
- Set budget limit for entire deck
- Track total deck cost in real-time
- Suggest budget alternatives to expensive staples
- Filter by price range
- Show most impactful budget swaps (e.g., "$100 swap saves you $500 and only loses 5% power")
- Display price breakdown by card type (creatures, spells, lands)

**Budget Tiers**:
- Budget tier ($50-150): Core strategies with budget staples
- Mid-tier ($200-500): Competitive synergies with mixed staples
- High-tier ($500+): Optimal cards regardless of cost

**Acceptance Criteria**:
- [ ] Total cost calculates accurately with real Scryfall pricing
- [ ] Budget alternatives are functionally similar (same effect, similar stats)
- [ ] Cost tracking updates in real-time
- [ ] Users can compare decks across budget tiers

---

### 4.2 AI Assistant (MVP+)

#### 4.2.1 AI Sideboard Chat
**Requirement**: Context-aware AI assistant that helps players with deck building questions without hindering experienced users

**Functional Requirements**:
- **Context Window Optimization**: Pull only relevant card data from API (grepping specific information)
  - Don't load entire deck context into every query
  - Query API for specific cards only when needed for answer
  - Cache recent card data for 5-minute windows
- **Beginner Mode** (Default):
  - Answer basic format questions (Commander rules, legality, restrictions)
  - Suggest beginner-friendly decks based on archetype
  - Explain card synergies and mechanics
  - Provide deck building guidance (mana curve, creature count, removal suite)
  - Suggest replacements for unavailable cards
  - Answer common mistakes

- **Advanced Mode** (Optional toggle):
  - Identify obscure synergies (search combo databases)
  - Verify complex interaction legality
  - Suggest competitive meta adjustments
  - Analyze deck against popular meta archetypes
  - Find unconventional tech cards for specific matchups

**Examples of AI Questions**:
- "What makes a good Commander deck?" → Explains strategy, structure, key card types
- "Is [card] legal in Commander?" → Checks format, color identity, banned list
- "How do I replace [expensive card]?" → Suggests alternatives from deck/via API lookup
- "What's a beginner-friendly deck archetype?" → Lists options with explanations
- "How do I improve my mana base?" → Analyzes deck, suggests fetch/dual lands
- "What are some obscure synergies with [card]?" → Searches combo databases

**AI Capabilities**:
- Powered by Gemini API (free tier) or OpenAI API
- Context: Current deck state (passed as JSON), user skill level, recent chat history
- Response time: < 3 seconds typical
- Safety: Filter out non-Magic questions, stay focused on deck building

**Context Management** (Token Optimization):
- **Small Context Requests**: When user asks general questions, don't include full deck
- **Targeted Requests**: When user asks about specific cards, query Scryfall API dynamically
- **Caching**: Store card details for 5 minutes to avoid duplicate API calls
- **Chunking**: If deck exceeds context window, summarize by color/archetype instead of listing all cards

**Acceptance Criteria**:
- [ ] AI answers basic Commander questions accurately
- [ ] AI correctly identifies legal/illegal cards
- [ ] Average response time < 3 seconds
- [ ] Token usage stays < 50% of context window for typical queries
- [ ] AI doesn't suggest banned cards or illegal plays
- [ ] Veteran players can disable beginner tips

---

#### 4.2.2 Beginner Onboarding
**Requirement**: AI-guided introduction for new players

**Functional Requirements**:
- Welcome message explaining Commander format (60-second overview)
- Step-by-step deck building tutorial
- Contextual tips during deck building (appears when user appears stuck)
- FAQ section with common beginner questions
- Link to external resources (format rules, popular streamers, community sites)

**Acceptance Criteria**:
- [ ] New users can build first deck guided by AI
- [ ] Tutorial doesn't interrupt experienced users
- [ ] All links are current and relevant

---

### 4.3 Secondary Features (Phase 2)

#### 4.3.3 Deck Sharing & Community
- Save deck with shareable URL
- View community deck statistics
- Comment/upvote decks
- Fork existing decks to create variants

#### 4.3.4 Deck History & Versions
- Track deck changes over time
- Compare two deck versions
- Revert to previous versions

#### 4.3.5 Playtest Simulator
- Mulligan simulator
- Opening hand statistics
- Interactive turn-by-turn play (future)

---

## 5. Technical Requirements

### 5.1 Frontend Architecture

##### Framework
- React + Vite
- Deployed on Vercel

#### UI & Styling
- Tailwind CSS
- shadcn/ui (Radix primitives)
- Dark/light theme support

#### State Management
- Zustand (deck state, filters, UI state)
- TanStack Query (server state, caching)

#### Charts & Visualization
- Recharts (deck stats, mana curve, distributions)

#### Responsibilities
- Deck builder UI
- Local validation (fast feedback)
- Optimistic UI updates
- Typed backend calls via Convex client (no direct DB access)

### 5.2 Backend Architecture (Convex)

#### Backend Style
- Convex backend (TypeScript)
- Functions: **queries**, **mutations**, **actions**
- Real-time subscriptions for reactive UI
- Stateless client; Convex manages scaling and caching

#### Hosting
- Backend: Convex (hosted)
- Frontend: Vercel (React + Vite)

#### Backend Stack

##### Runtime
- Convex (TypeScript runtime for queries/mutations + Node.js runtime for actions)

##### Function Types
- **Queries**: read-only, cached/reactive reads
- **Mutations**: writes + invariants/authorization checks
- **Actions**: call third-party services (Scryfall, AI providers)

#### API Design
- Typed function calls (generated client API), not REST

Example (conceptual):

```
query    cards.search
mutation decks.save
query    decks.get
mutation decks.validate
action   ai.chat
```

### 5.3 Data Layer (Convex)

#### Primary Database
- Convex database (JSON-like documents with a relational data model + indexes)

#### Stored Data
- User profiles (linked to Clerk user id)
- Saved decks
- Deck versions
- Shared deck metadata
- Optional AI chat history (for debugging/feedback)

#### Caching Strategy
- Prefer caching at the **Convex layer** (cached queries) and/or a small **Convex cache table** for expensive external calls
- Keep Scryfall card payloads out of the primary deck tables (store only ids + minimal metadata)

#### Cache TTL (suggested)
- Card search results: 24 hours
- Pricing data: 12 hours
- AI card lookups: 5 minutes

### 5.4 External API Integrations

#### Scryfall API
- Used for:
  - Card search
  - Card legality
  - Pricing data
- Accessed via Convex **actions**
- Cached to avoid rate limits and reduce latency

#### AI Integration

##### Provider
- Google Gemini (free tier) OR OpenAI (fallback)

##### AI Access
- Convex action:

```
action ai.chat
```

##### Context Strategy
- Deck summary JSON (not full deck)
- On-demand card lookups
- Skill-level toggle (beginner / advanced)

##### Safety
- Rate limiting per user
- Prompt guards to prevent non-MTG queries

### 5.5 Authentication (Clerk + Convex)

#### Auth Provider
- Clerk

#### Auth Methods
- Email/password (optional)
- OAuth (Google, GitHub)

#### Auth Flow
- Frontend authenticates with Clerk (Clerk React components)
- Convex is configured to accept Clerk tokens
- Convex functions read the authenticated identity and enforce per-user access in code
- Deck persistence requires authentication; anonymous mode remains local-only

### 5.6 Backend Responsibilities (Convex)

#### Convex Handles
- Deck persistence
- Deck legality validation (server-side source of truth on save)
- Commander rule enforcement
- AI orchestration
- Scryfall API abstraction + caching
- Budget calculations
- Combo/synergy analysis

#### Frontend Handles
- UI validation
- Drag/drop interactions
- Deck composition state
- Chart rendering
- Offline draft decks (IndexedDB)

### 5.7 Performance Targets (Serverless-Adjusted)

| Feature | Target |
|---------|--------|
| Card search | < 500ms |
| Deck validation | < 100ms |
| AI response | < 3s |
| Cold start | < 1s (edge preferred) |
| API response | < 800ms |

### 5.8 Deployment Overview

```
Frontend (Vercel)
   |
   | Convex client (queries / mutations / actions)
   v
Convex Backend (hosted)
   |
   ├── Convex Database (decks, users, metadata)
   ├── Scryfall API (via Convex actions + caching)
   └── AI Provider (Gemini / OpenAI) (via Convex actions)
```

### 5.9 Why This Stack Works (For You)

- Free-tier friendly
- No servers to maintain
- Scales automatically
- Works perfectly with Vercel + Vite
- Clean separation of concerns
- Easy to evolve into paid SaaS later

---

## 6. Success Metrics & KPIs

### Engagement Metrics
- **Active Users**: 1,000+ monthly active users (MAU) by end of Q2 2026
- **Decks Created**: 500+ decks per month
- **AI Chat Usage**: 40% of users interact with AI assistant
- **Return Rate**: 30% of users return within 7 days

### Quality Metrics
- **Deck Legality**: 99%+ of exported decks are legal
- **AI Accuracy**: 95%+ of AI recommendations are correct
- **Uptime**: 99.5% availability
- **Performance**: 95th percentile page load < 2 seconds

### User Satisfaction
- **NPS (Net Promoter Score)**: > 50
- **Support Tickets**: < 5 per 100 active users per month
- **Feature Requests**: Track top 5 most-requested features

### Business Metrics
- **Cost per User**: < $0.50 for API and infrastructure
- **User Retention**: 25% month-over-month retention after first use
- **Conversion**: If monetized, track conversion rate to premium tier (future)

---

## 7. User Stories

### Story 1: New Player Builds First Deck
**As a** beginner player  
**I want to** build my first Commander deck with guidance  
**So that** I can play with friends without embarrassing legality errors

**Acceptance Criteria**:
- [ ] AI suggests a beginner-friendly archetype
- [ ] All cards added are legal in Commander
- [ ] Deck statistics guide me toward balanced mana curve
- [ ] I complete my first deck in under 30 minutes

---

### Story 2: Veteran Finds Obscure Synergy
**As a** competitive player  
**I want to** find obscure card synergies I might have missed  
**So that** my deck is optimized and surprising

**Acceptance Criteria**:
- [ ] System identifies non-obvious synergies (beyond keyword matches)
- [ ] Suggestions include specific card interactions
- [ ] I can dismiss tips if I already know them
- [ ] Combo finder doesn't slow down my workflow

---

### Story 3: Budget Player Optimizes for Cost
**As a** budget-conscious player  
**I want to** build a competitive deck for under $200  
**So that** I can play competitively without breaking the bank

**Acceptance Criteria**:
- [ ] I can set a budget limit and see real-time cost tracking
- [ ] System suggests functional replacements for expensive cards
- [ ] Total deck cost is accurate to within 5% of actual market value
- [ ] I understand the trade-offs of budget swaps

---

### Story 4: Player Exports and Shares Deck
**As a** player  
**I want to** export my deck in standard formats and share with friends  
**So that** they can easily import it into other tools or build it

**Acceptance Criteria**:
- [ ] I can export as plaintext (one card per line)
- [ ] I can export in MTG Arena format
- [ ] I can generate a TappedOut link
- [ ] Export is copy-paste ready with proper formatting

---

## 8. Constraints & Dependencies

### Technical Constraints
- **API Rate Limits**: Scryfall API has fair-use policy; cache aggressively
- **Context Window**: LLM context windows limit deck analysis; optimize token usage
- **Browser Storage**: Use IndexedDB for offline deck storage (5-10MB per user)
- **Mobile Responsiveness**: Optimize for tablets and smaller screens (optional Phase 2)

### Business Constraints
- **Launch Timeline**: MVP in Q2 2026 (4 months from January)
- **Team Size**: Solo or 2-person team
- **Budget**: Free tier APIs only (Scryfall free, Gemini free tier)
- **Maintenance**: Must be maintainable by 1-2 developers post-launch

### Data Dependencies
- Scryfall API (latest card data, pricing, legality)
- Commander banned list (updated quarterly)
- User deck data (PostgreSQL)

---

## 9. Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| API rate limiting impacts performance | Medium | High | Implement aggressive caching (Redis), batch requests |
| AI LLM returns incorrect suggestions | Medium | Medium | Fine-tune prompts, test extensively, provide "report issue" button |
| Complex deck interactions not validated | Low | High | Start with simple validation, gradually expand with community feedback |
| User churn after initial usage | Medium | High | Improve onboarding, add social features (deck sharing) |
| Scryfall API changes/breaks | Low | High | Monitor API changes, use semantic versioning for integration |
| Hosting costs exceed budget | Low | Medium | Use free/cheap tiers (Vercel, Render), monitor usage |

---

## 10. Appendix: Glossary

- **Commander**: MTG format with 100-card singleton decks led by a legendary creature
- **Singleton**: Only one copy of each card allowed (except basic lands)
- **CMC**: Converted Mana Cost (sum of mana symbols on card)
- **Color Identity**: All mana colors present in card's mana cost or rules text
- **Synergy**: Interaction between cards that produces value greater than individual cards
- **Mana Ramp**: Cards that accelerate mana production to cast higher-cost spells
- **Tutor**: Card that searches another card from deck/library
- **Legality**: Whether a card is permitted in a specific format
- **AI Chat**: Contextual assistant providing format guidance and deck suggestions

---

**Document Status**: Ready for stakeholder review  
**Next Steps**: Engineering team review, technical feasibility assessment, sprint planning