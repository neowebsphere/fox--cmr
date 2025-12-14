# 🚀 Wix-Style Page Builder: Cursor Setup Guide

**For Existing Next.js 15 + Supabase + chadcn/ui Dashboard**

---

## 📋 Project Integration Strategy

You have an existing production stack:
- ✅ Next.js 15 (App Router)
- ✅ Supabase (PostgreSQL + Auth)
- ✅ chadcn/ui (Component library)
- ✅ TypeScript + Tailwind CSS
- ✅ Zustand (likely for state)

**This guide adjusts all 32 prompts to integrate seamlessly** with your existing infrastructure without breaking anything.

---

## 🔄 Adaptation Strategy

### What STAYS the same:
- Your current database schema (extend, don't replace)
- Your Supabase auth + RLS policies
- Your existing chadcn/ui components
- Your Tailwind config and design tokens
- Your project structure and routing

### What WE ADD:
1. **Wizard flow** (`/wizard` routes) — self-contained
2. **Editor modules** (`/editor/[siteId]`) — isolated
3. **New Zustand stores** (wizard, editor, localization) — parallel to existing
4. **New API routes** (`/api/wizard/*`, `/api/templates/*`) — RESTful
5. **Database tables** (Site, Page, Template, Localization) — Supabase tables
6. **Editor components** (`/components/Editor/*`) — reuse chadcn/ui base

**Zero breaking changes. Everything is additive.**

---

## 📚 Module Structure (Adapted)

### Module 1: Infrastructure & Integration (3 Prompts)
✅ **Skip traditional setup** — you have it
- **Prompt 1.1:** Global Types (extend your existing types.ts)
- **Prompt 1.2:** Design System Tokens (add to your Tailwind config)
- **Prompt 1.3:** Zustand Stores (add to lib/stores/)

### Module 2: Wizard Flow (5 Prompts)
🆕 **All new, zero conflicts**
- **Prompt 2.1:** Wizard Router (`app/wizard/*`)
- **Prompt 2.2:** Geo Selector Component
- **Prompt 2.3:** Language Selector Component
- **Prompt 2.4:** Template Selector Component
- **Prompt 2.5:** Summary & Site Creation

### Module 3: Editor Core (6 Prompts)
🆕 **All new, reuses chadcn/ui**
- **Prompt 3.1:** Editor Layout Shell (`app/editor/[siteId]`)
- **Prompt 3.2:** Top Navigation Bar
- **Prompt 3.3:** Canvas (Main Area)
- **Prompt 3.4:** Left Sidebar (Pages + Blocks)
- **Prompt 3.5:** Right Sidebar (Inspector)
- **Prompt 3.6:** Drag-Drop Setup (dnd-kit)

### Module 4: Localization & AI (4 Prompts)
🆕 **New features, integrates with your auth**
- **Prompt 4.1:** LocalizationPanel Component
- **Prompt 4.2:** AI Translation Service (OpenAI integration)
- **Prompt 4.3:** Market & Language Data
- **Prompt 4.4:** Translation API Routes

### Module 5: Templates System (3 Prompts)
🆕 **Template management, new DB tables**
- **Prompt 5.1:** Template JSON Schema
- **Prompt 5.2:** Seed Template Data
- **Prompt 5.3:** Template API Routes

### Module 6: Polish & Deployment (4 Prompts)
✅ **Partially existing, optimization focus**
- **Prompt 6.1:** Dark Mode (you likely have this)
- **Prompt 6.2:** Animations & Transitions
- **Prompt 6.3:** Accessibility & SEO Audit
- **Prompt 6.4:** Build & Deployment Optimization

### Module 7: Database & API (2 Prompts)
🔄 **Adapt to Supabase**
- **Prompt 7.1:** Supabase Schema Migrations
- **Prompt 7.2:** Wizard Complete API (Supabase integration)

---

## 🗄️ Database Integration (Supabase)

### Current Stack:
- You likely have `users` table (Supabase auth)
- Custom tables for your dashboard

### What we ADD:

**New Tables in Supabase:**

```sql
-- Sites table
CREATE TABLE sites (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  slug TEXT UNIQUE NOT NULL,
  description TEXT,
  market VARCHAR(50),
  default_language VARCHAR(10),
  languages TEXT[] DEFAULT ARRAY[]::TEXT[],
  direction VARCHAR(3) DEFAULT 'ltr',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, slug)
);

-- Pages table
CREATE TABLE pages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  site_id UUID NOT NULL REFERENCES sites(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  slug TEXT NOT NULL,
  meta_title TEXT,
  meta_description TEXT,
  content JSONB,
  published BOOLEAN DEFAULT FALSE,
  published_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(site_id, slug)
);

-- Templates table
CREATE TABLE templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  category VARCHAR(50),
  description TEXT,
  thumbnail TEXT,
  mobile_img TEXT,
  meta JSONB,
  layout JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Localizations table
CREATE TABLE localizations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  page_id UUID NOT NULL REFERENCES pages(id) ON DELETE CASCADE,
  block_id VARCHAR(255),
  source_language VARCHAR(10),
  target_language VARCHAR(10),
  source_text TEXT,
  translated_text TEXT,
  status VARCHAR(50) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(page_id, block_id, target_language)
);

-- Enable RLS for security
ALTER TABLE sites ENABLE ROW LEVEL SECURITY;
ALTER TABLE pages ENABLE ROW LEVEL SECURITY;
ALTER TABLE localizations ENABLE ROW LEVEL SECURITY;

-- RLS Policies: users can only see their own sites
CREATE POLICY "Users can view own sites" ON sites
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can create sites" ON sites
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own sites" ON sites
  FOR UPDATE USING (auth.uid() = user_id);

-- Pages inherit from sites RLS
CREATE POLICY "Users can view own site pages" ON pages
  FOR SELECT USING (
    site_id IN (SELECT id FROM sites WHERE user_id = auth.uid())
  );

CREATE POLICY "Users can update own site pages" ON pages
  FOR UPDATE USING (
    site_id IN (SELECT id FROM sites WHERE user_id = auth.uid())
  );

CREATE POLICY "Users can delete own site pages" ON pages
  FOR DELETE USING (
    site_id IN (SELECT id FROM sites WHERE user_id = auth.uid())
  );

-- Localizations inherit from pages RLS
CREATE POLICY "Users can view own page localizations" ON localizations
  FOR SELECT USING (
    page_id IN (
      SELECT id FROM pages 
      WHERE site_id IN (SELECT id FROM sites WHERE user_id = auth.uid())
    )
  );

CREATE POLICY "Users can update own page localizations" ON localizations
  FOR UPDATE USING (
    page_id IN (
      SELECT id FROM pages 
      WHERE site_id IN (SELECT id FROM sites WHERE user_id = auth.uid())
    )
  );
```

**In your codebase:**
- Keep using Supabase client (`@supabase/supabase-js`)
- No Prisma ORM needed (use raw queries or RPC functions)
- RLS policies protect all data

---

## 📁 Folder Structure (Add to Existing)

```
your-project/
├── app/
│   ├── dashboard/          # ✅ EXISTING
│   ├── wizard/             # 🆕 NEW
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   ├── geo/
│   │   │   └── page.tsx
│   │   ├── language/
│   │   │   └── page.tsx
│   │   ├── template/
│   │   │   └── page.tsx
│   │   └── summary/
│   │       └── page.tsx
│   └── editor/             # 🆕 NEW
│       └── [siteId]/
│           └── page.tsx
│
├── components/
│   ├── Dashboard/          # ✅ EXISTING (reuse)
│   ├── Editor/             # 🆕 NEW
│   │   ├── EditorLayout.tsx
│   │   ├── Canvas.tsx
│   │   ├── TopBar.tsx
│   │   ├── LeftSidebar.tsx
│   │   ├── RightSidebar.tsx
│   │   ├── Inspector/
│   │   │   ├── PropertiesTab.tsx
│   │   │   ├── StylesTab.tsx
│   │   │   └── LocalizationTab.tsx
│   │   └── blocks/
│   │       ├── HeadingBlock.tsx
│   │       ├── TextBlock.tsx
│   │       ├── ButtonBlock.tsx
│   │       ├── ImageBlock.tsx
│   │       ├── FormBlock.tsx
│   │       └── BlockRenderer.tsx
│   └── Wizard/             # 🆕 NEW
│       ├── GeoSelector.tsx
│       ├── LanguageSelector.tsx
│       ├── TemplateSelector.tsx
│       └── WizardSummary.tsx
│
├── lib/
│   ├── types.ts            # ✅ EXTEND (add Site, Page, Block types)
│   ├── constants.ts        # 🆕 NEW (AFFILIATE_MARKETS data)
│   ├── stores/             # 🆕 NEW
│   │   ├── wizardStore.ts
│   │   ├── editorStore.ts
│   │   ├── localizationStore.ts
│   │   └── uiStore.ts
│   ├── schemas/            # 🆕 NEW
│   │   └── templateSchema.ts
│   ├── supabase.ts         # 🆕 NEW (client helpers)
│   ├── api/                # 🆕 NEW (utilities)
│   │   └── ai.ts           # OpenAI integration
│   └── validation.ts       # 🆕 NEW (Zod schemas)
│
├── app/api/
│   ├── wizard/             # 🆕 NEW
│   │   └── complete/
│   │       └── route.ts
│   ├── templates/          # 🆕 NEW
│   │   ├── route.ts
│   │   └── [id]/
│   │       └── route.ts
│   └── localize/           # 🆕 NEW
│       └── route.ts
│
└── .env.local              # ✅ EXTEND (add new vars)
```

---

## 🔌 Integration Checklist

### Phase 1: Prep Existing Code
- [ ] Review your current `lib/types.ts` — note existing types
- [ ] Check your Tailwind config — list colors, spacing
- [ ] Audit Zustand stores — note naming conventions
- [ ] Document Supabase tables — list columns
- [ ] Check auth setup — how you store `user_id`

### Phase 2: Extend Database (Supabase)
- [ ] Run SQL migrations above (copy-paste into Supabase SQL editor)
- [ ] Enable RLS policies
- [ ] Test RLS with your auth user
- [ ] Verify foreign key relationships

### Phase 3: Add Types
- [ ] Merge Site, Page, Template types into existing `lib/types.ts`
- [ ] Keep your existing types untouched
- [ ] Export all types from single source

### Phase 4: Create Stores
- [ ] Add new Zustand stores (`wizard`, `editor`, `localization`)
- [ ] Don't touch existing stores
- [ ] Test store initialization in components

### Phase 5: Build Wizard
- [ ] Run Prompts 2.1–2.5 (fully self-contained)
- [ ] Test wizard flow: `/wizard/geo → /wizard/language → /wizard/template → /wizard/summary`
- [ ] Verify site creation in Supabase

### Phase 6: Build Editor
- [ ] Run Prompts 3.1–3.6 (editor UI)
- [ ] Wire editor to load site from Supabase
- [ ] Test block selection, property editing
- [ ] Verify page save to Supabase

### Phase 7: Polish
- [ ] Run Prompts 4.1–6.4 (AI, animations, accessibility)
- [ ] Audit dark mode compatibility
- [ ] Test on mobile (responsive)

---

## 🎯 Adjusted Prompt Instructions

### For Prompts 1.1–1.3 (Infrastructure):

**Add this context to your Cursor prompt:**

```
I have an existing Next.js 15 + Supabase + chadcn/ui dashboard.
Do NOT replace existing code, only extend it:

1. Extend lib/types.ts: add Site, Page, Block, Template interfaces
2. Extend tailwind.config.ts: add RTL utilities, design tokens
3. Create new lib/stores/ directory: wizardStore, editorStore, localizationStore

Keep existing:
- Auth setup (Supabase auth)
- Database client
- Component library (chadcn/ui)
- Zustand stores (if any)

Avoid:
- Replacing tsconfig.json
- Changing Next.js config
- Modifying existing components
```

### For Prompts 2.1–2.5 (Wizard):

**Add this context:**

```
Create new wizard flow in app/wizard/* routes.
Requirements:
- Use existing Supabase client (@supabase/supabase-js)
- Reuse chadcn/ui Button, Card, Select components
- Follow existing project style (colors, spacing)
- Use Zustand wizardStore for state management
- Save created sites to Supabase (not local DB)

API endpoint: POST /api/wizard/complete
- Extract user_id from Supabase auth
- Create site + page in Supabase
- Return { siteId, pageId } for redirect to /editor/[siteId]

Technologies:
- Next.js 15 App Router
- Supabase (PostgreSQL + RLS)
- TypeScript strict mode
- chadcn/ui components
```

### For Prompts 3.1–3.6 (Editor):

**Add this context:**

```
Create editor in app/editor/[siteId]/* routes.
Requirements:
- Load site + page from Supabase (not Prisma)
- Use Supabase for all CRUD operations
- Reuse chadcn/ui components (Button, Input, Select, Tabs, etc.)
- Integrate with existing design system
- Support RTL via dir attribute on root container
- Use Zustand editorStore for page state

Data flow:
1. Load Site from Supabase by siteId
2. Load Page from Supabase by pageId (from URL or default)
3. Initialize editorStore with page.content (JSON blocks)
4. Render Canvas, Sidebars
5. On block change: updateBlock() → save to Supabase

No Prisma, no localStorage. Supabase is source of truth.

Design tokens (match existing):
- Primary: #208084
- Secondary: #5E5240
- Background: #fafafa
- Text: #111827
```

### For Prompts 4.1–5.3 (Localization & Templates):

**Add this context:**

```
Localization & Templates setup:
- Templates stored in Supabase `templates` table
- Localizations stored in Supabase `localizations` table
- Use existing Supabase client for queries
- Integrate OpenAI API for AI translations
- Use Zod for schema validation

API endpoints:
- GET /api/templates — fetch templates with filters
- POST /api/localize — translate block content
- GET /api/localize/status — check translation progress

Auth: All endpoints use Supabase auth (get user_id from request)

Integration:
- Use @supabase/supabase-js client
- Follow existing error handling patterns
- Use existing TypeScript types
```

---

## 🚀 Execution Timeline (For Your Setup)

| Day | Duration | Tasks | Deliverable |
|-----|----------|-------|-------------|
| **1** | 3–4h | **Module 1:** Types + Tokens + Stores | TypeScript + state ready |
| **2** | 2–3h | **Module 2:** Wizard flow | Working onboarding |
| **3** | 3–4h | **Module 3:** Editor UI | Functional editor |
| **4** | 2–3h | **Module 4–5:** Localization + Templates | AI features |
| **5** | 1–2h | **Module 6:** Polish | Production-ready |
| | **9–14h TOTAL** | | **Full builder** |

---

## 💾 Supabase Client Helpers

Create `lib/supabase.ts`:

```typescript
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)

// Get authenticated user
export async function getCurrentUser() {
  const { data: { user } } = await supabase.auth.getUser()
  return user
}

// Fetch user's sites
export async function getUserSites(userId: string) {
  const { data, error } = await supabase
    .from('sites')
    .select('*')
    .eq('user_id', userId)
  
  if (error) throw error
  return data
}

// Fetch single site with pages
export async function getSiteWithPages(siteId: string) {
  const { data: site, error: siteError } = await supabase
    .from('sites')
    .select('*')
    .eq('id', siteId)
    .single()
  
  if (siteError) throw siteError

  const { data: pages, error: pagesError } = await supabase
    .from('pages')
    .select('*')
    .eq('site_id', siteId)
  
  if (pagesError) throw pagesError

  return { site, pages }
}

// Create new site
export async function createSite(data: {
  userId: string
  name: string
  slug: string
  market: string
  defaultLanguage: string
  direction: string
}) {
  const { data: site, error } = await supabase
    .from('sites')
    .insert([data])
    .select()
    .single()
  
  if (error) throw error
  return site
}

// Create new page
export async function createPage(data: {
  siteId: string
  title: string
  slug: string
  content: any
}) {
  const { data: page, error } = await supabase
    .from('pages')
    .insert([data])
    .select()
    .single()
  
  if (error) throw error
  return page
}

// Update page content
export async function updatePageContent(pageId: string, content: any) {
  const { data, error } = await supabase
    .from('pages')
    .update({ 
      content, 
      updated_at: new Date().toISOString() 
    })
    .eq('id', pageId)
    .select()
    .single()
  
  if (error) throw error
  return data
}

// Fetch templates
export async function getTemplates(filters?: { 
  category?: string
  market?: string 
}) {
  let query = supabase.from('templates').select('*')
  
  if (filters?.category) {
    query = query.eq('category', filters.category)
  }
  
  const { data, error } = await query
  
  if (error) throw error
  return data
}

// Fetch single template
export async function getTemplate(id: string) {
  const { data, error } = await supabase
    .from('templates')
    .select('*')
    .eq('id', id)
    .single()
  
  if (error) throw error
  return data
}

// Save localization
export async function saveLocalization(data: {
  pageId: string
  blockId: string
  sourceLanguage: string
  targetLanguage: string
  sourceText: string
  translatedText: string
}) {
  const { data: result, error } = await supabase
    .from('localizations')
    .upsert([data], { onConflict: 'page_id,block_id,target_language' })
    .select()
    .single()
  
  if (error) throw error
  return result
}

export default supabase
```

---

## 🔑 Environment Variables

Add to `.env.local`:

```bash
# Existing (keep as is)
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJ...
SUPABASE_SERVICE_ROLE_KEY=eyJ...

# New (add for wizard/editor)
NEXT_PUBLIC_API_URL=http://localhost:3000

# AI/Localization
OPENAI_API_KEY=sk-...

# Template seeding (optional)
SEED_TEMPLATES=true
```

---

## 🧪 Testing Strategy

### Before starting prompts:
1. **Verify Supabase connection:**
   ```bash
   npx supabase status
   # or test in Supabase dashboard
   ```

2. **Test existing dashboard loads:**
   ```bash
   npm run dev
   # Visit /dashboard — should work
   ```

3. **Verify chadcn/ui works:**
   - Try creating a test component using chadcn Button, Card

### After each module:
1. **Type check:**
   ```bash
   npx tsc --noEmit
   ```

2. **Lint:**
   ```bash
   npm run lint
   ```

3. **Browser test:**
   ```bash
   npm run dev
   # Visit new routes, interact with UI
   ```

4. **Database verify:**
   - Check Supabase dashboard for new records
   - Verify RLS policies working (users see only own data)

---

## ⚠️ Common Gotchas

### 1. **Supabase Auth Timing**

When using `getCurrentUser()` in Server Components:

```typescript
// ❌ Won't work in App Router Server Components
const user = await supabase.auth.getUser()

// ✅ Use cookies instead (recommended)
import { cookies } from 'next/headers'
const cookieStore = await cookies()
const sessionToken = cookieStore.get('sb-auth-token')
```

**Solution:** Use Supabase auth helper:
```bash
npm install @supabase/ssr
```

### 2. **Client vs Server Components**

- **Server:** Load data from Supabase, pass as props
- **Client:** 'use client' — use Zustand stores, handle interactions

```typescript
// app/editor/[siteId]/page.tsx (Server)
export default async function EditorPage({ params }) {
  const site = await getSiteWithPages(params.siteId) // Server-side
  return <EditorLayout siteData={site} />  // Pass to Client
}

// components/Editor/EditorLayout.tsx (Client)
'use client'
export function EditorLayout({ siteData }) {
  const editorStore = useEditorStore()
  // Use Zustand, handle interactions
}
```

### 3. **RLS Policy Issues**

If editor can't load own site:

```sql
-- Verify RLS policy allows user to select their sites
SELECT * FROM sites WHERE user_id = auth.uid()

-- Check in SQL editor in Supabase dashboard
```

### 4. **Type Conflicts**

If you have existing `User` or `Page` types:

```typescript
// ✅ Use namespaces to avoid conflicts
export interface Site { ... }
export interface Page { ... }

export namespace Editor {
  export interface Block { ... }
  export interface Section { ... }
}
```

---

## 📊 Expected Result Timeline

| Phase | Duration | Deliverable |
|-------|----------|------------|
| Setup & Infrastructure | 1–2 hours | Extended types, stores, DB tables |
| Wizard Flow | 2–3 hours | Working `/wizard/` onboarding |
| Editor Core | 3–4 hours | Canvas, sidebars, block selection |
| Features | 2–3 hours | AI localization, templates |
| Polish | 1–2 hours | Dark mode, animations, a11y |
| **TOTAL** | **9–14 hours** | **Production-ready builder** |

---

## 📞 Next Steps

1. **Review this guide** — understand integration strategy
2. **Check your existing code** — note types, store patterns, DB schema
3. **Create Supabase tables** — run SQL migrations
4. **Start Prompt 1.1** — extend types in Cursor
5. **Follow execution timeline** — day by day

**Each prompt is self-contained** — copy-paste into Cursor, customize context, get code.

---

## 🎨 Prompt Customization Template

For every prompt, add this prefix to your Cursor IDE:

```
PROJECT CONTEXT:
- Framework: Next.js 15 (App Router)
- Database: Supabase (PostgreSQL) + RLS
- Components: chadcn/ui + Tailwind CSS
- State: Zustand (existing + new stores)
- Auth: Supabase auth (preserve existing setup)

REQUIREMENTS:
- Use existing Supabase client
- Reuse chadcn/ui components (Button, Card, Input, etc.)
- Follow project design tokens: Primary #208084, Secondary #5E5240
- Support RTL via dir attribute
- No breaking changes to existing code
- Use TypeScript strict mode

[Copy relevant integration notes from prompt section above]
```

---

## ✅ Pre-Flight Checklist

- [ ] Existing Next.js 15 project running
- [ ] Supabase connected and authenticated
- [ ] chadcn/ui components working
- [ ] Zustand stores (if existing) accessible
- [ ] Tailwind CSS configured
- [ ] TypeScript strict mode enabled
- [ ] Git repo ready for commits
- [ ] Node.js 20+ installed
- [ ] All `.env` variables set
- [ ] Supabase tables reviewed (ready to add new ones)
- [ ] Cursor IDE open and ready
- [ ] 32 prompts downloaded/saved

**Ready to start? Begin with Prompt 1.1 in Module 1.** 🚀

---

## 📖 Module Quick Reference

| Module | Prompts | Hours | Status |
|--------|---------|-------|--------|
| 1: Infrastructure | 1.1–1.3 | 1–2h | ⏳ Ready to start |
| 2: Wizard | 2.1–2.5 | 2–3h | ⏳ Depends on Module 1 |
| 3: Editor | 3.1–3.6 | 3–4h | ⏳ Depends on Module 2 |
| 4: Localization | 4.1–4.4 | 2–3h | ⏳ Depends on Module 3 |
| 5: Templates | 5.1–5.3 | 1–2h | ⏳ Can run in parallel |
| 6: Polish | 6.1–6.4 | 1–2h | ⏳ Can run in parallel |
| 7: Database | 7.1–7.2 | 1h | ⏳ Run first (setup) |

---

**Happy building! 🎨✨**
