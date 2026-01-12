# MTG Commander Deck Builder - Documentation Suite
## Complete Project Documentation (Updated)

**Created**: January 2026  
**Updated**: January 2026  
**Status**: Ready for Development  
**Version**: 1.2 (Updated for Clerk + Convex Stack)

---

## 📋 Documentation Files

### 1. **Product Requirements Document (PRD)** ✅ UPDATED
**File**: `MTG-PRD.md`

Comprehensive product specification including:
- Executive summary and problem statement
- User personas (new player, casual, veteran)
- Feature requirements (MVP and Phase 2)
- **UPDATED Technical Requirements** (Serverless architecture)
- Success metrics and KPIs
- Risk analysis and mitigation

**Key Technical Changes in v1.2**:
- Frontend: **React + Vite + Tailwind CSS + shadcn/ui + Zustand + TanStack Query + Recharts**
- Backend: **Convex** (queries/mutations/actions; no custom REST server)
- Database: **Convex** (reactive document DB + indexes)
- Authentication: **Clerk** (Email/OAuth)
- AI: **Gemini API or OpenAI** with context optimization (via Convex actions)
- Caching: **Convex caching + optional edge caching** for Scryfall-heavy reads
- Deployment: **Vercel** (frontend) + **Convex** (backend)

**Use This For**: 
- Engineering team planning and sprint breakdown
- Stakeholder alignment and feature prioritization
- Success criteria and acceptance testing

---

### 2. **User Flow Documentation** ✅ UPDATED
**File**: `User-Flow-v1.1.md`

Visual and textual user journey maps for all major flows:
- New user onboarding (Clerk Auth + tutorial)
- Main deck builder (Zustand state, Convex functions)
- AI chat integration (context optimization, token efficiency)
- Budget deck building
- Card search & filtering (Convex caching + optional edge caching)
- Deck analysis & export

**Updates for v1.2**:
- **Clerk Auth flows** (email signup, OAuth, anonymous)
- **Convex function references** (cards.search, decks.save, ai.chat, etc.)
- **Zustand state management** for deck building
- **Caching strategies** for card search performance (Convex caching + optional edge caching)
- **Recharts visualizations** for deck statistics
- **IndexedDB support** for offline anonymous deck storage

**Includes**:
- Decision points and branches by skill level
- System responses and feedback states
- Edge cases (partner commanders, reprints, banned updates)
- Performance targets (< 500ms search, < 100ms validation, < 3s AI)
- Accessibility considerations

**Use This For**:
- Frontend developer implementation guide
- QA test case creation
- UX/UI designer wireframing
- Understanding user interactions at granular level

---

### 3. **Database Architecture** ✅ UPDATED
**File**: `Database-Architecture-v1.1.md`

Complete data layer design (Convex):
- Core tables: `users`, `decks`, `deckCards`, `deckVersions`, `aiChatHistory` (optional), `cardsCache` (optional)
- **Clerk + Convex auth integration** (no password storage in app DB)
- Authorization enforced in Convex functions (no DB-side RLS)
- Caching strategy for Scryfall-heavy reads (Convex caching and/or optional edge caching)
- Relationships and document IDs
- Indexes and query optimization
- Convex function patterns for queries/mutations/actions

**Key Design Decisions for v1.2**:
- **Scryfall card data**: Cached (Convex cache table and/or optional edge), not stored as full card rows in the primary deck tables
- **User data**: Clerk identity mapped into a Convex `users` table
- **Deck data**: Convex tables with indexes; permissions enforced in code
- **Authentication**: Clerk tokens validated by Convex
- **No DB connections**: Convex manages infra; client just calls functions
- **Quick queries**: < 100ms deck operations via strategic indexes

**Example Functions (Conceptual)**:
- `cards.search` (Scryfall → caching)
- `decks.save` (Persist deck)
- `decks.get` (Load deck)
- `decks.validate` (Validate legality)
- `ai.chat` (AI assistant via Gemini/OpenAI)

**Use This For**:
- Database engineer setup (Convex schema + indexes)
- Backend developer Convex function implementation
- DevOps configuration (no servers to manage!)
- Query optimization and performance tuning

---

### 4. **Design System** ✅ UPDATED
**File**: `Design-System-v1.1.md`

Complete UI/UX design specification with shadcn/ui:
- Design philosophy and core principles
- Color palette (semantic + MTG mana colors + dark mode)
- Typography system (Tailwind scales, weights, spacing)
- **shadcn/ui component library** (Radix UI + Tailwind)
- Custom components (Card, ManaCost, DeckStats charts)
- Layout patterns (3-column deck builder, responsive breakpoints)
- Tailwind CSS configuration (extended colors, spacing)
- Storybook setup and component stories
- Accessibility checklist (WCAG 2.1 AA)
- Icons, animations, and dark mode implementation
- Recharts integration for deck statistics

**Color Highlights**:
- Primary: Teal (#208D9F) for CTAs
- Success: Green (#22C55E) for legal decks
- Warning: Orange (#F97316) for issues
- Error: Red (#EF4444) for violations
- Dark mode with inverted palette
- Mana colors for card type differentiation

**Key Updates for v1.1**:
- **shadcn/ui components** (no custom component library needed)
- **Tailwind CSS configuration** with extended color palette
- **Recharts integration** for mana curve and color distribution
- **Storybook setup** for component documentation
- Dark mode support via Tailwind `dark:` prefix
- Responsive breakpoints (sm, md, lg, xl)

**Use This For**:
- UI/UX designer creating components in Storybook
- Frontend developer styling with Tailwind + shadcn/ui
- QA visual regression testing
- Accessibility compliance verification

---

### 5. **Clerk (Auth) Reference**
**File**: `Clerk.md`

Reference material for Clerk authentication (React quickstart).

**Use This For**:
- Choosing sign-in/up components
- Environment variables and key setup
- Styling guidance (`appearance`)

---

### 6. **Convex (Backend) Reference**
**File**: `Convex.md`

Reference index for Convex concepts (schema, queries/mutations/actions, auth integrations, and MCP server docs).

**Use This For**:
- Convex schema and function patterns
- Clerk ↔ Convex integration references
- Agent/MCP tooling references

---

## 🚀 How to Use This Documentation

### For Product Managers
1. Start with **PRD** for feature scope and success metrics
2. Reference **User Flows** for stakeholder demos
3. Use **Design System** colors/layout for mockups

### For Frontend Developers
1. Review **PRD** technical stack (React + Vite + shadcn/ui)
2. Check **User Flows** for API endpoints and interaction patterns
3. Reference **Design System** for component library (shadcn/ui)
4. Check **Database Architecture** for API contract specs
5. Implement with: React + Vite + Tailwind CSS + shadcn/ui + Zustand + TanStack Query

### For Backend Developers (Convex)
1. Read **PRD** section 5 (Technical Requirements)
2. Study **Database Architecture** for Convex schema and authorization patterns
3. Review **User Flows** for required functions
4. Check **PRD** success metrics for performance targets
5. Deploy on: Convex (backend) + Vercel (frontend)

### For UI/UX Designers
1. Start with **Design System** (shadcn/ui components)
2. Reference **User Flows** for layout and navigation
3. Check **PRD** for user personas and priorities
4. Use Storybook for component documentation
5. Test with: Dark mode, responsive breakpoints, accessibility

### For DevOps/Infrastructure
1. Review **PRD** section 5 (Deployment diagram)
2. No servers to manage! Deployment is: Vercel (frontend) + Convex (backend) + Clerk (auth)
3. Check **Database Architecture** for Convex setup
4. Configure: environment variables (Clerk + Convex), caching strategy for Scryfall-heavy reads

### For QA/Testing
1. Create test cases from **User Flows**
2. Verify components against **Design System** specs
3. Check database queries from **Database Architecture**
4. Validate success metrics from **PRD** KPIs
5. Test: Responsive design, dark mode, accessibility, API endpoints

---

## 📊 Quick Reference

### Key Numbers
- **MVP Timeline**: Q2 2026 (4 months from January)
- **Target Users**: 1,000+ MAU by end of Q2
- **Deck Building Time**: 20-60 minutes (varies by skill level)
- **Card Database**: 10,000+ Commander-legal cards
- **Performance**: < 500ms search, < 100ms validation, < 3s AI response

### Tech Stack (Updated for v1.2)
- **Frontend**: React 18 + Vite + Tailwind CSS + shadcn/ui + Zustand + TanStack Query + Recharts
- **Backend**: Convex (TypeScript queries/mutations/actions)
- **Database**: Convex (document DB + indexes)
- **Auth**: Clerk (Email/OAuth: Google, GitHub)
- **Caching**: Convex caching + optional edge caching (Scryfall-heavy reads)
- **AI**: Google Gemini (free tier) or OpenAI (fallback)
- **APIs**: Scryfall (free, unlimited), Gemini/OpenAI (AI)
- **Deployment**: Vercel (frontend) + Convex (backend)

### Cost Estimate (Free Tier)
- **Vercel**: Free tier (sufficient for MVP)
- **Convex**: Free tier (sufficient for MVP; monitor usage)
- **Clerk**: Free tier (sufficient for MVP auth)
- **Scryfall API**: Free, unlimited
- **Gemini API**: Free tier (with rate limiting)
- **Total Cost**: $0 for MVP (upgrade later if needed)

### Core Features (MVP)
✅ Advanced card search and filtering  
✅ Drag-and-drop deck builder  
✅ Real-time deck statistics (mana curve, color distribution)  
✅ Commander format legality validation  
✅ Card combo finder (synergy detection)  
✅ Budget optimization tools  
✅ Context-aware AI chat assistant (token-optimized)  
✅ Export/import (plaintext, MTG Arena, JSON, shareable links)  
✅ User authentication (Clerk)  
✅ Cloud deck persistence (Convex)  

### Phase 2 Features (Post-Launch)
- 🔮 Community deck sharing and voting
- 🔮 Deck version history and comparisons
- 🔮 Playtest simulator and mulligan stats
- 🔮 Mobile app (iOS/Android)
- 🔮 Social features (comments, favorites, follows)
- 🔮 Advanced analytics and meta tracking

---

## 🎯 Success Metrics

### Engagement
- 1,000+ Monthly Active Users (MAU)
- 500+ decks created per month
- 40% of users interact with AI chat
- 30% of users return within 7 days

### Quality
- 99%+ deck legality accuracy
- 95%+ AI recommendation accuracy
- 99.5% uptime (Vercel SLA)
- 95th percentile page load < 2 seconds

### User Satisfaction
- NPS (Net Promoter Score) > 50
- < 5 support tickets per 100 active users/month
- 25% month-over-month retention

---

## 📞 Document Maintenance

### Version Control
- All documents versioned in Git
- Use Git for change tracking
- Update version numbers in document headers
- Current version: **1.2** (updated for Clerk + Convex stack)

### Stakeholder Review Schedule
- **PRD**: Product team reviews (weekly)
- **User Flows**: Design team reviews (iterate as needed)
- **Database Architecture**: Backend team reviews (before implementation)
- **Design System**: Entire team establishes once (reference tool)

### When to Update
- Major tech stack changes → Update all docs
- Feature additions → Update PRD + affected flows
- API endpoint changes → Update Database + User Flows
- Design changes → Update Design System + User Flows

---

## 📎 Related Resources

### External Documentation
- **Scryfall API Docs**: https://scryfall.com/docs/api
- **Magic: The Gathering API**: https://docs.magicthegathering.io
- **Commander Format Rules**: https://magic.wizards.com/en/rules
- **MTG Banned List**: https://magic.wizards.com/en/game-info/gameplay/rules-and-formats/banned-restricted

### Technology Documentation
- **React**: https://react.dev
- **Vite**: https://vitejs.dev
- **Tailwind CSS**: https://tailwindcss.com
- **shadcn/ui**: https://ui.shadcn.com
- **Zustand**: https://github.com/pmndrs/zustand
- **TanStack Query**: https://tanstack.com/query
- **Recharts**: https://recharts.org
- **Convex**: https://www.convex.dev
- **Clerk**: https://clerk.com
- **Vercel**: https://vercel.com
- **Gemini API**: https://ai.google.dev

### Tools Mentioned
- **Figma**: UI/UX design and prototyping
- **Storybook**: Component library and documentation
- **Postman**: API testing and documentation
- **Git/GitHub**: Version control and collaboration
- **Vercel**: Frontend + serverless deployment
- **Convex**: Database + server functions + realtime subscriptions
- **Clerk**: Authentication + user management

---

## ✅ Getting Started Checklist

- [ ] **Week 1**: Review all 4 documents with full team
- [ ] **Week 1**: Clarify questions, get stakeholder sign-off on PRD
- [ ] **Week 2**: Create Figma designs from Design System (shadcn/ui)
- [ ] **Week 2**: Set up Clerk app (auth) + Convex project (backend)
- [ ] **Week 3**: Set up Vercel project (frontend) + Convex deployment (backend)
- [ ] **Week 3**: Frontend team begins component library in Storybook
- [ ] **Week 3**: Backend team implements Convex function skeleton (queries/mutations/actions)
- [ ] **Week 4**: Integration testing (frontend ↔ Convex ↔ Clerk)
- [ ] **Week 4**: User testing with early alpha version

---

## 📄 Document Status

| Document | Version | Status | Last Updated | Focus |
|----------|---------|--------|--------------|-------|
| PRD | 1.0 | Ready | Jan 2026 | Serverless architecture, React + shadcn/ui |
| User Flows | 1.2 | Ready | Jan 2026 | Clerk Auth, Convex functions, caching |
| Database Architecture | 1.2 | Ready | Jan 2026 | Convex schema/indexes, code-level auth, no full card cache |
| Design System | 1.1 | Ready | Jan 2026 | shadcn/ui, Tailwind CSS, Recharts |

---

## 🎬 Next Steps (In Order)

1. **Assign Document Owners**: Each document has a lead reviewer
2. **Team Kickoff Meeting**: 1-hour sync with engineering, design, product
3. **Environment Setup**:
   - [ ] Vercel project created + Git connected
   - [ ] Clerk app created + keys configured
   - [ ] Convex project created + schema initialized
   - [ ] GitHub repo set up with PRD/docs
4. **Component Library**: Design team creates Storybook components
5. **Backend Foundation**: Backend team scaffolds Convex functions
6. **Frontend Foundation**: Frontend team sets up React + Vite + shadcn/ui
7. **Integration**: Connect frontend to Convex functions (auth via Clerk)
8. **MVP Development**: 12-week sprint (Q2 2026 target)
9. **Testing**: QA, user testing, performance optimization
10. **Launch**: Deploy to Vercel + Convex (+ Clerk)

---

## 💡 Key Advantages of This Stack

✅ **Zero Server Management**: Vercel handles everything  
✅ **Free Tier Friendly**: Fits $0 budget for MVP  
✅ **Scales Automatically**: No DevOps headaches  
✅ **Type-Safe**: TypeScript frontend + backend  
✅ **Component Library Built-in**: shadcn/ui is production-ready  
✅ **Fast Development**: Vite dev server, hot reloading  
✅ **Database Managed**: Convex handles scaling and operations; Clerk handles auth  
✅ **Beautiful UI**: Tailwind CSS + shadcn/ui = professional look  
✅ **Great DX**: React + Vite is a joy to work with  
✅ **Future-Proof**: Easy to upgrade as product grows  

---

**Questions?** Refer to the specific document sections or schedule a team sync.  
**Ready to build?** Start with the PRD for feature scope, then dive into your discipline-specific document.

Good luck building the best MTG Commander deck builder on the web! 🎴✨

---

**Updated for Clerk + Convex Stack (v1.1 → v1.2)**  
**All documents align with Vercel + Clerk + Convex architecture**  
**Ready for immediate development!**