# User Flow Documentation
## MTG Commander Deck Builder

**Document Version**: 1.2  
**Last Updated**: January 2026  
**Updated For**: Vercel Frontend + Clerk Auth + Convex Backend

---

## 1. Overview

This document outlines the primary user flows for the MTG Commander Deck Builder application. User flows map the paths users take to accomplish key objectives, including decision points, system responses, and alternative routes based on user skill level.

### Flow Notation
- **Oval** → Start/End points and user actions
- **Rectangle** → System screens/pages
- **Diamond** → Decision points (if/then branches)
- **Arrow** → Flow direction and transitions
- **Note** → Contextual information or constraints

### User Segments
1. **New Player**: First time using the app, needs guidance
2. **Casual Player**: Familiar with Commander, builds decks occasionally
3. **Veteran Player**: Experienced, wants efficient workflows

---

## 2. Primary User Flows

### 2.1 New User Onboarding Flow

```
START (First Visit)
    ↓
[Landing Page]
    ↓
    ◇ "Sign up" or "Continue with Google/GitHub"?
    ├─ "Email/Password" → [Clerk SignUp] → Verify email (if required)
    ├─ "Google OAuth" → Clerk OAuth redirect → Signed in
    └─ "Skip login" → Proceed anonymously (IndexedDB storage only)
    ↓
[Onboarding Modal]
- "Welcome to MTG Commander Deck Builder"
- Brief format explanation (60 seconds)
- "Start your first deck?" button
    ↓
    ◇ Skip or Continue?
    ├─ "Skip" → [Dashboard/Home]
    └─ "Continue" → [Deck Builder] (Tutorial Mode enabled)
    ↓
[Tutorial Deck Builder]
- AI Assistant visible: "Let's build your first Commander deck!"
- Guided steps appear sequentially
    ↓
Step 1: Choose Commander
- [Commander Search Box] (queries Scryfall via Convex action: cards.search)
- AI suggests legendary creatures for beginners
- User selects one (or AI suggests one)
    ↓
Step 2: Choose Archetype
- AI asks: "What playstyle interests you?"
  Options: Aggressive (creatures), Control (removal/draw), Combo
- AI provides beginner-friendly options
    ↓
Step 3: Add Core Cards
- AI: "Let's add the core cards for your archetype"
- Displays suggested cards by type (creatures, spells, lands)
- User clicks "Add to Deck" or searches own cards
    ↓
Step 4: Deck Check
- [Deck Statistics Panel] shows:
  - Mana curve (suggests adjustments)
  - Color distribution
  - Card count (warns if under 100)
  - Legality status (all legal cards?)
    ↓
Step 5: Export
- [Export Options]:
  - Download plaintext list
  - Copy to clipboard
  - Share link to deck (mutation: decks.save → returns deck id)
    ↓
[Success Screen]
- "Your deck is ready!"
- "Play tips" or "Continue building"
    ↓
END (Deck saved to Convex, user can explore features)
```

**Alternative Paths**:
- User wants to quit tutorial → Return to dashboard anytime
- User has questions → AI sideboard always available
- User wants to build without tutorial → Skip to direct deck builder

**Storage Notes**:
- Authenticated users: Deck persisted to Convex database
- Anonymous users: Deck stored in IndexedDB locally (no cloud sync)

---

### 2.2 Deck Builder Main Flow (Casual/Veteran Player)

```
START (User clicks "Build Deck" or "New Deck")
    ↓
[Deck Builder Dashboard]
Displays:
- Left: Card search interface
- Center: Deck list (current cards, stored in Zustand state)
- Right: Deck statistics (Recharts charts)
- Top-right: AI Sideboard toggle
    ↓
Step 1: Select Commander
- [Commander Search Box]
    ◇ Enter commander name
    ├─ Query: Convex action cards.search (Scryfall + caching)
    ├─ Results found → [Card List] → User clicks card
    └─ No results → Suggestions appear
    ↓
[Commander Selected]
- Display: Color identity, legality, card image
- Confirm button: "Set as Commander"
    ↓
Step 2: Add Cards to Deck
Loop: User searches and adds cards
    ↓
[Card Search] (Client-side + Convex-backed cache)
- Input: Card name, type, color, CMC, price range, etc.
- Results: Real-time list from Convex cache or Scryfall (< 500ms)
    ↓
[Card Detail]
- Display: Image, mana cost, rules text, legality, price
- Buttons: "Add to Deck" or "Quick Add (4x)"
    ↓
[Real-time Validation] (Client + Server)
- Client: Quick checks (singleton, color identity)
- Server: Convex mutation decks.validate for full legality check
- Display: ✓ Legal or ✗ Illegal (reason shown)
    ↓
    ◇ Legal or Illegal?
    ├─ Legal → Add to deck (Zustand state update)
    ├─ Warning (e.g., duplicate) → Show warning, allow override
    └─ Illegal → Prevent add, show reason
    ↓
[Deck Updated] (Real-time state sync)
- Card appears in deck list
- Statistics recalculate (Recharts re-render)
- Warnings shown if triggered
    ↓
    ◇ Continue adding cards or review deck?
    ├─ Continue → Back to [Card Search]
    └─ Review → [Deck Analysis]
    ↓
Step 3: Deck Analysis & Optimization
[Deck Statistics Panel] (Recharts visualization)
- Mana Curve Chart (distribution by CMC)
- Color Distribution (pie chart)
- Card Type Breakdown
- Recommendations:
  - "Add 2 more removal spells"
  - "Land count is high, consider swapping for creatures"
  - "Great mana ramp setup!"
    ↓
    ◇ Satisfied or optimize further?
    ├─ Optimize → [Combo Finder] or return to search
    └─ Satisfied → Continue to validation
    ↓
Step 4: Combo Finder (Optional)
[Combo Finder Results]
- Display identified synergies:
  - "Token generation + sacrifice outlets" (3 synergies found)
  - "Landfall + fetch lands" (suggested cards)
  - Highlight participating cards
    ↓
    ◇ Accept suggestions or skip?
    ├─ Add suggested card → Back to [Card Search] with suggestion
    └─ Skip → Continue
    ↓
Step 5: Budget Check (Optional)
[Budget Analysis]
- Total deck cost: $XXX (from cached Scryfall prices)
- Cost by card type breakdown
- Suggestions: "Swap [card] for cheaper [alternative]"
    ↓
    ◇ Optimize for budget or ignore?
    ├─ Optimize → Suggest swaps, user approves/rejects
    └─ Ignore → Continue
    ↓
Step 6: Deck Legality Validation
[Convex mutation: decks.validate]
- Server checks: singleton, color identity, banned list
- Returns validation results
    ↓
[Validation Results Display]
- Display: ✓ Legal Deck or ✗ Issues Found
- Issues breakdown:
  - Card count (must be 100)
  - Singleton violations
  - Color identity violations
  - Banned cards
    ↓
    ◇ All legal?
    ├─ Yes → [Export/Save]
    └─ No → Show errors, prompt fixes
    ↓
[Fix Issues]
- User removes illegal cards
- Statistics update
- Validation rechecks
    ↓
Step 7: Save & Export
[Save Dialog]
- Deck name input
- Description (optional)
- Public/Private toggle (Phase 2)
    ↓
[Convex mutation: decks.save] (Persist to Convex)
- Deck saved to Convex database
- Generate shareable URL
    ↓
[Export Options]
◇ Choose export format:
    ├─ Plaintext (copy to clipboard)
    ├─ MTG Arena format
    ├─ Share link (unique deck URL)
    └─ Download JSON
    ↓
END (Deck complete, user can view, edit, or build another)
```

---

### 2.3 AI Chat Integration Flow

```
START (User clicks AI Sideboard button)
    ↓
[AI Sideboard Panel Opens]
- Right panel slides in
- AI greeting: "Hi! I'm here to help. What do you want to know?"
- Chat history visible
- Input box ready for questions
    ↓
[User Types Question]
Examples:
- "Is [card] legal in Commander?"
- "How do I improve my mana curve?"
- "What's a good beginner archetype?"
- "Why is [card] good with [other card]?"
    ↓
[AI Processing] (Convex action: ai.chat)
- Determine question type:
  - Format/legality question
  - Deck optimization suggestion
  - Card interaction question
  - General Commander knowledge
    ↓
    ◇ Question type?
    ├─ Format/Legality → Query Scryfall API for card data
    ├─ Optimization → Analyze deck state (from Zustand), generate suggestion
    ├─ Interaction → Search combo databases
    └─ General Knowledge → Use LLM knowledge
    ↓
[Context Optimization] (Token-efficient)
- Beginner mode: Include deck summary JSON if < 2KB
- Veteran mode: Don't include full deck unless asked
- Cache recent card data (5-min TTL in Convex cache)
- Use deck summary instead of card list if large
    ↓
[LLM Query] (Gemini API or OpenAI)
- Send: Question + minimal context
- Max tokens: 150 (optimize output)
- Temperature: 0.3 (deterministic, accurate responses)
- Timeout: 3 seconds
    ↓
[Response Generated]
- Display: AI answer (< 3 seconds typical)
- Format: Markdown with card links
- Examples included for complex topics
    ↓
[User Action]
    ◇ Follow up or act on suggestion?
    ├─ Follow up question → Back to [User Types Question]
    ├─ Accept suggestion (e.g., "add [card]") → Add card to deck
    ├─ Dismiss → Acknowledge, hide from suggestions
    └─ Report issue → Flag response for review
    ↓
[Chat Continues]
- Full conversation visible in sidebar
- Can reference previous messages
    ↓
END (User closes sideboard or navigates away)
```

**AI Sideboard Decision Points**:
- **Always Visible** for new players (tutorial mode)
- **Toggle-able** for casual/veteran players
- **Never Intrusive**: No pop-ups, only responds to explicit questions

---

### 2.4 Budget Deck Building Flow

```
START (User clicks "Build Budget Deck")
    ↓
[Budget Setup Screen]
- Input: Maximum budget ($)
- Slider: $50 → $500+
- Suggested budgets: "Casual ($100)", "Competitive ($300)", "Optimal ($500+)"
    ↓
[Select Archetype]
- Choose playstyle
- Show decks built at this budget for reference
    ↓
[Deck Builder (Budget Mode)]
- All cards tagged with cached price from Scryfall
- Filter available: [Under Budget] button
- Warnings: "This deck exceeds budget by $X" (real-time)
    ↓
    ◇ Exceeds budget?
    ├─ Yes, show alternatives:
    │   - "Swap [expensive card] for [budget alternative]? Save $X"
    │   - User accepts → Card swapped
    └─ No, continue building
    ↓
[Budget Analysis Panel]
- Total cost progress bar
- Cost breakdown by card type
- "Most expensive cards" list
    ↓
Step: Optimize Recommendations (Convex action: decks.optimizeBudget)
- "Swap [card] ($X) for [card] ($X cheaper, similar effect)"
    ↓
    ◇ Accept optimization?
    ├─ Yes → Update deck, recalculate
    └─ No → Continue
    ↓
[Final Review]
- "Deck cost: $XXX of $YYY budget"
- Legality check
- Export (Convex mutation: decks.save)
    ↓
END (Saved within budget constraint)
```

---

### 2.5 Card Filtering & Search Flow

```
START (User enters search box)
    ↓
[Search Input] (Client-side debounce 300ms)
- User types: Card name, partial name, or filter syntax
    ↓
[Real-time Search]
- Convex action cards.search (cached, < 500ms typical)
- As user types, results filter (debounced)
    ↓
[Results Display]
- Show: Card image, name, type, mana cost, price
- Max 20 results initially, "Load more" button
    ↓
[Filter Panel] (Left sidebar)
Optional filters (all client-side, API handles bulk):
- Card type (creature, spell, land)
- Color (W, U, B, R, G, colorless)
- CMC range (slider: 0-10+)
- Price range (slider: $0-$100)
- Keyword (flying, draw, sacrifice, etc.)
- Format legality (Commander legal only)
- In/out of budget (if budget mode active)
    ↓
    ◇ Apply filters?
    ├─ Yes → Results filter in real-time (< 500ms via Convex caching)
    └─ No → Browse results
    ↓
[Click Card]
- [Card Detail Panel] shows:
  - Full image (hi-res from Scryfall)
  - Mana cost
  - Type line
  - Rules text
  - Flavor text
  - Price (cached)
  - Format legality
  - Similar cards
    ↓
[Card Actions]
    ◇ Next action?
    ├─ "Add to deck" → Add 1 copy (check legality client-side)
    ├─ "Quick add (4x)" → For basic lands/search results
    ├─ "View combos" → Show synergies in current deck
    └─ "Share card" → Generate card link
    ↓
END (Back to search or deck builder)
```

---

### 2.6 Deck Analysis & Export Flow

```
START (User clicks "Analyze Deck" or "Export")
    ↓
[Deck Analysis Tab]
Displays (all client-side with Recharts):
- Mana Curve Chart (bar chart by CMC)
- Color Distribution (pie chart)
- Card Type Breakdown (stacked bar)
- Creature count, avg power/toughness
- Average CMC
- Card draw count
- Removal count
- Recommendations (warnings/suggestions)
    ↓
[Recommendations Engine]
- "Creature count: 24 (good)"
- "Land count: 38 (optimal for this strategy)"
- "Low removal count: Consider adding board wipes"
- "Mana curve skews high: Add 2-3 low-cost creatures"
    ↓
    ◇ Accept recommendations?
    ├─ Click recommendation → [Card Suggestion]
    ├─ Dismiss → Hide for session
    └─ Ignore → Continue to export
    ↓
[Export Tab]
◇ Choose format:
    ├─ Plaintext (standard format, copy-paste)
    │   Example:
    │   1x Commander Name
    │   1x Card 1
    │   1x Card 2
    │   ...
    │
    ├─ MTG Arena Format
    │   (If card available in Arena)
    │
    ├─ Share Link
    │   Generate URL: app.com/decks/[id]
    │   QR code for mobile
    │
    └─ JSON Download
        Preserves deck metadata
    ↓
[Copy/Download]
- "Copy to clipboard" → Success message
- "Download file" → .txt or .json file saved
- "Share link" → URL copied, QR displayed
    ↓
END (Exported, can share with friends/community)
```

---

## 3. User Flows by Skill Level

### 3.1 New Player Journey (30-minute path)

```
Clerk Auth (create account or OAuth)
    ↓
Onboarding Modal
    ↓
Choose Beginner Archetype (AI suggests)
    ↓
Add Core Cards (AI recommends, 30-40 cards)
    ↓
Mana Curve Review (AI guides: "Add 2 more creatures")
    ↓
Legality Check (Auto-validates via Convex mutation: decks.validate)
    ↓
Export & Save to Convex
    ↓
Done!
```

**Key Features Highlighted**: AI guidance, simple statistics, step-by-step prompts, cloud persistence

---

### 3.2 Casual Player Journey (45-minute path)

```
Sign in (email or OAuth)
    ↓
Search & Add Cards (20 min, via Convex action: cards.search)
    ↓
Optimize Mana Curve (AI suggestions + manual adjustments)
    ↓
Check Combos (Identify 2-3 synergies)
    ↓
Review Statistics (Recharts visualizations)
    ↓
Export & Save to Convex
```

**Key Features Highlighted**: Combo finder, statistics, budget awareness, shareable decks

---

### 3.3 Veteran Player Journey (60+ minute path)

```
Sign in (email or OAuth)
    ↓
Search by Advanced Filters (Convex action: cards.search)
    ↓
Build with Specific Synergies in Mind (minimal AI help)
    ↓
Optimize for Meta/Budget (optional)
    ↓
Query AI for Obscure Interactions (if needed, Convex action: ai.chat)
    ↓
Fine-tune & Export
```

**Key Features Highlighted**: Advanced search, combo database, context-aware AI, no noise

---

## 4. Decision Points & Branches

### 4.1 Skill Level Detection
- **First visit**: Show onboarding modal
- **Returning user**: Remember preference (Convex user profile)
- **Manual toggle**: User can switch "Beginner Mode" anytime

### 4.2 Tutorial vs. Direct Builder
- **New player**: Default to tutorial
- **Casual/Veteran**: Skip directly to builder
- **Option to restart tutorial** always available

### 4.3 AI Sideboard Visibility
- **Beginner**: Always visible, expanded by default
- **Casual**: Visible, collapsed by default
- **Veteran**: Hidden by default, toggle to show

### 4.4 Validation & Error Handling
```
Card Added (Zustand state update)
    ↓
    ◇ Singleton violation? (Client-side check)
    ├─ Yes (2+ copies) → Show warning, ask to confirm or remove
    └─ No → Continue
    ↓
    ◇ Color identity mismatch? (Client-side check)
    ├─ Yes → Prevent add, show error: "Card color outside Commander's identity"
    └─ No → Continue
    ↓
    ◇ Banned card? (Cached banned list / Scryfall check)
    ├─ Yes → Prevent add, show error with Scryfall link
    └─ No → Add to deck
    ↓
Server: Convex mutation decks.validate (full check on save)
```

---

## 5. System Responses & Feedback

### 5.1 Success States
- ✅ Card added to deck (green toast notification)
- ✅ Deck saved successfully (toast + cloud icon)
- ✅ Deck is legal (green badge)
- ✅ Decklist exported (copy confirmation)

### 5.2 Warning States
- ⚠️ Duplicate card (but basic lands allowed)
- ⚠️ Unbalanced mana curve
- ⚠️ Few creatures/removal/draw
- ⚠️ Deck is incomplete (< 100 cards)

### 5.3 Error States
- ❌ Card is banned in Commander
- ❌ Color identity mismatch
- ❌ API timeout (retry button)
- ❌ Network error (show offline message)

---

## 6. Edge Cases

### 6.1 Partner Commanders
- Allow selection of two commanders (with color identity union)
- Display combined color identity
- Validate both commanders' restrictions

### 6.2 Card Reprints
- Multiple versions of same card (different art, prices)
- Let user choose version (for budget/preference)
- Price updates from Scryfall via Convex caching

### 6.3 Banned List Updates
- Scheduled job (Convex) polls Scryfall weekly
- Notify users if their saved deck becomes illegal
- Show: "Card X was recently banned on [date]"

### 6.4 Offline Mode
- Draft decks stored in IndexedDB
- Allow editing offline
- Sync to Convex when reconnected
- Show "offline" badge in UI

### 6.5 Anonymous Users
- Can build and export decks locally
- Cannot save to cloud (encourage sign-up)
- Warn before closing: "You'll lose unsaved deck"

---

## 7. Performance Considerations

| Action | Target Time | Strategy |
|--------|-----------|----------|
| Card search | < 500ms | Convex caching + Scryfall |
| Deck validation | < 100ms | Client-side + Convex mutation |
| Deck statistics | < 50ms | Recharts re-render optimization |
| AI response | < 3 sec | Streaming response, progress indicator |
| Page load | < 2 sec | Code splitting, Vite optimization |

---

## 8. Accessibility Considerations

- All interactive elements keyboard-accessible (Tab navigation)
- Color-blind friendly palette (avoid red-green only indicators)
- Alt text for all card images
- Aria labels for buttons/inputs
- Screen reader support for deck statistics
- High contrast mode support

---

**Document Status**: Updated for Vercel + Clerk + Convex stack  
**Next Steps**: Implement Clerk auth, Convex functions, and a caching strategy for Scryfall
