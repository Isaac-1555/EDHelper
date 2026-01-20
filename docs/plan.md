# MTG Commander Deck Builder - Implementation Plan

**Version**: 1.0  
**Created**: January 2026  
**Target Release**: Q2 2026 (MVP)  
**Timeline**: ~12 weeks (5 milestone phases)

---

## Overview

This plan outlines the implementation phases for building the MTG Commander Deck Builder application. Each phase includes specific tasks with checkboxes for tracking progress, along with integrated testing and documentation tasks.

---

## Phase 1: Foundation & Infrastructure (Weeks 1-2)

**Goal**: Set up project structure, authentication, and database foundation.

### Checklist

- [ ] **Project Setup**
  - [ ] Initialize React + Vite project
  - [ ] Configure Tailwind CSS
  - [ ] Install and configure shadcn/ui
  - [ ] Set up TypeScript with strict mode
  - [ ] Configure ESLint and Prettier
  - [ ] Create folder structure (`/components`, `/lib`, `/hooks`, `/stores`)

- [ ] **Convex Backend Setup**
  - [ ] Create Convex project
  - [ ] Define schema.ts (users, decks, deckCards, cardsCache)
  - [ ] Create indexes for common queries
  - [ ] Set up environment variables

- [ ] **Clerk Authentication**
  - [ ] Create Clerk application
  - [ ] Configure OAuth providers (Google, GitHub)
  - [ ] Integrate ClerkProvider in React app
  - [ ] Create sign-in/sign-up pages
  - [ ] Implement Clerk ↔ Convex auth integration
  - [ ] Create users table sync on first login

- [ ] **Deployment Pipeline**
  - [ ] Connect repo to Vercel
  - [ ] Configure Convex deployment
  - [ ] Set up environment variables in Vercel
  - [ ] Verify dev/prod deployment flow

- [ ] **Testing & Documentation**
  - [ ] Set up Vitest for unit tests
  - [ ] Create first smoke test
  - [ ] Document setup process in README

---

## Phase 2: Core Deck Builder (Weeks 3-5)

**Goal**: Build the main deck building interface with card search and state management.

### Checklist

- [ ] **State Management (Zustand)**
  - [ ] Create deck store (cards, commander, metadata)
  - [ ] Implement add/remove card actions
  - [ ] Handle quantity updates (basic lands)
  - [ ] Persist draft decks to IndexedDB (anonymous users)

- [ ] **Card Search & Scryfall Integration**
  - [ ] Create Convex action for Scryfall API calls
  - [ ] Implement card search with caching (cardsCache table)
  - [ ] Build search input with debounce (300ms)
  - [ ] Create filter panel (color, CMC, type, price)
  - [ ] Display search results with card images
  - [ ] Implement card detail modal

- [ ] **Deck Builder UI**
  - [ ] Create 3-column layout (filters | deck | stats)
  - [ ] Build commander selection flow
  - [ ] Implement deck list component
  - [ ] Add card count and warnings display
  - [ ] Create responsive breakpoints (tablet/mobile)

- [ ] **Deck Persistence (Convex)**
  - [ ] Implement `decks.save` mutation
  - [ ] Implement `decks.get` query
  - [ ] Implement `decks.listByUser` query
  - [ ] Add authorization checks in functions
  - [ ] Create deck save/load UI

- [ ] **Testing & Documentation**
  - [ ] Test card search performance (<500ms)
  - [ ] Test deck save/load cycle
  - [ ] Write component stories in Storybook
  - [ ] Update User Flow documentation

---

## Phase 3: Validation & Statistics (Weeks 6-8)

**Goal**: Add real-time deck validation, statistics, and combo detection.

### Checklist

- [ ] **Deck Validation**
  - [ ] Client-side singleton check
  - [ ] Client-side color identity validation
  - [ ] Implement `decks.validate` mutation (server-side)
  - [ ] Fetch and cache banned list from Scryfall
  - [ ] Display validation status (legal/warning/error)
  - [ ] Show clear error messages with fix suggestions

- [ ] **Deck Statistics (Recharts)**
  - [ ] Mana curve bar chart
  - [ ] Color distribution pie chart
  - [ ] Card type breakdown chart
  - [ ] Average CMC calculation
  - [ ] Land/creature/removal counts
  - [ ] Recommendations engine ("Add more removal")

- [ ] **Combo/Synergy Finder**
  - [ ] Define synergy categories (tokens+sacrifice, landfall, etc.)
  - [ ] Scan deck for keyword matches
  - [ ] Display identified synergies
  - [ ] Suggest missing combo pieces

- [ ] **Budget Tools**
  - [ ] Display card prices from Scryfall cache
  - [ ] Calculate total deck cost
  - [ ] Show cost breakdown by type
  - [ ] Implement budget filter mode
  - [ ] Create `decks.optimizeBudget` action

- [ ] **Testing & Documentation**
  - [ ] Test validation accuracy (99%+ target)
  - [ ] Test statistics calculation
  - [ ] Verify budget calculations match Scryfall
  - [ ] Update Database Architecture docs

---

## Phase 4: AI Assistant & Export (Weeks 9-11)

**Goal**: Integrate AI chat assistant and complete export functionality.

### Checklist

- [ ] **AI Chat Integration**
  - [ ] Create `ai.chat` Convex action
  - [ ] Configure Gemini API (or OpenAI fallback)
  - [ ] Implement context optimization (deck summary, not full list)
  - [ ] Build AI sideboard panel UI
  - [ ] Handle streaming responses
  - [ ] Add skill level toggle (beginner/advanced mode)

- [ ] **AI Capabilities**
  - [ ] Answer format/legality questions
  - [ ] Provide deck optimization suggestions
  - [ ] Explain card interactions
  - [ ] Suggest beginner-friendly archetypes
  - [ ] Rate limit per user

- [ ] **Export Functionality**
  - [ ] Plaintext export (copy to clipboard)
  - [ ] MTG Arena format export
  - [ ] JSON download
  - [ ] Generate shareable deck URL
  - [ ] QR code generation (optional)

- [ ] **User Onboarding**
  - [ ] Create welcome modal for new users
  - [ ] Build step-by-step tutorial mode
  - [ ] AI greeting and guidance prompts
  - [ ] Skip tutorial option for veterans

- [ ] **Testing & Documentation**
  - [ ] Test AI response time (<3s)
  - [ ] Verify AI doesn't suggest banned cards
  - [ ] Test export formats match standards
  - [ ] Document AI prompts and guardrails

---

## Phase 5: Polish & Launch (Week 12)

**Goal**: Final polish, accessibility, performance optimization, and launch.

### Checklist

- [ ] **UI/UX Polish**
  - [ ] Implement dark mode toggle
  - [ ] Add loading states and skeletons
  - [ ] Create toast notifications
  - [ ] Verify all animations work smoothly
  - [ ] Review and fix responsive breakpoints

- [ ] **Accessibility**
  - [ ] Keyboard navigation audit
  - [ ] Color contrast verification (4.5:1)
  - [ ] Alt text for all card images
  - [ ] ARIA labels for interactive elements
  - [ ] Screen reader testing

- [ ] **Performance Optimization**
  - [ ] Code splitting (lazy load routes)
  - [ ] Image optimization for card images
  - [ ] Verify Lighthouse score >90
  - [ ] Check cold start times

- [ ] **Edge Cases**
  - [ ] Partner commander support
  - [ ] Card reprint handling
  - [ ] Offline mode (draft decks in IndexedDB)
  - [ ] Anonymous user warnings

- [ ] **Launch Preparation**
  - [ ] Create production Convex deployment
  - [ ] Configure production environment variables
  - [ ] Set up error monitoring (optional)
  - [ ] Final QA pass
  - [ ] Deploy to production

- [ ] **Documentation**
  - [ ] Update all docs to final state
  - [ ] Create user-facing help content
  - [ ] Document known limitations

---

## Success Criteria (MVP)

| Metric | Target |
|--------|--------|
| Card search latency | < 500ms |
| Deck validation latency | < 100ms |
| AI response time | < 3 seconds |
| Page load (95th percentile) | < 2 seconds |
| Deck legality accuracy | 99%+ |
| Lighthouse performance | > 90 |

---

## Post-MVP Roadmap (Future Phases)

- [ ] Community deck sharing and voting
- [ ] Deck version history and comparisons
- [ ] Playtest simulator with mulligan stats
- [ ] Mobile app (React Native)
- [ ] Social features (comments, favorites, follows)
- [ ] Advanced analytics and meta tracking

---

## Quick Reference

### Tech Stack
- **Frontend**: React 18 + Vite + Tailwind CSS + shadcn/ui + Zustand + TanStack Query + Recharts
- **Backend**: Convex (queries/mutations/actions)
- **Database**: Convex (document DB + indexes)
- **Auth**: Clerk (Email + OAuth)
- **AI**: Google Gemini (free tier) or OpenAI
- **APIs**: Scryfall (cards, pricing, legality)
- **Deployment**: Vercel (frontend) + Convex (backend)

### Key Documents
- `MTG-PRD.md` - Product requirements and features
- `User-Flow-v1.1.md` - User journey maps
- `Database-Architecture-v1.1.md` - Convex schema and functions
- `Design-System-v1.1.md` - UI components and styling
- `Clerk.md` - Authentication reference
- `Convex.md` - Backend reference

---

**Last Updated**: January 2026  
**Status**: Ready for Development
