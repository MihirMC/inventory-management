---
name: sidebar-redesign
description: Redesigns the Vue 3 application UI from a horizontal top navigation bar into a modern SaaS-style vertical sidebar layout with consistent spacing and a polished professional look. Use this skill when asked to add a sidebar, convert the top nav to a sidebar, or do a SaaS UI redesign.
---

# Sidebar Redesign

Transform the existing horizontal top-nav layout into a modern SaaS-style interface with a fixed vertical navigation sidebar on the left.

---

## MANDATORY: Delegation Rule

**All `.vue` file modifications MUST be delegated to the `vue-expert` subagent using the Task tool.** This is required by CLAUDE.md. Do not directly edit `.vue` files yourself — spawn a `vue-expert` task with the full specification of each change.

---

## Overview

### Current Layout
```
.app (flex column)
  .top-nav (sticky, 70px, white, z-index:100)
    .nav-container → .logo + .nav-tabs (6 horizontal links) + LanguageSwitcher + ProfileMenu
  FilterBar (sticky, top:70px, z-index:90)
  .main-content (max-width:1600px, padding:1.5rem 2rem)
    router-view
```

### Target Layout
```
.app (flex row)
  .sidebar (fixed, 240px wide, full height, dark bg #0f172a)
    .sidebar-header  → logo + subtitle
    .sidebar-nav     → 6 vertical router-links with SVG icons (flex:1)
    .sidebar-footer  → LanguageSwitcher + ProfileMenu (bottom)
  .app-body (margin-left:240px, flex column, min-width:0)
    FilterBar (sticky, top:0)
    .main-content (flex:1, padding:1.5rem 2rem)
      router-view
```

### Files to Modify (in this order)
1. `client/src/components/FilterBar.vue` — 2 CSS property changes
2. `client/src/components/ProfileMenu.vue` — add `placement` prop + 1 CSS rule
3. `client/src/components/LanguageSwitcher.vue` — add `placement` prop + 1 CSS rule
4. `client/src/App.vue` — full template restructure + full style replacement

---

## Step 1 — FilterBar.vue

**File:** `client/src/components/FilterBar.vue`

Two changes in the `<style scoped>` block:

**Change 1:** Fix sticky position — no longer below a top nav:
```css
/* BEFORE */
.filters-bar {
  top: 70px;
}

/* AFTER */
.filters-bar {
  top: 0;
}
```

**Change 2:** Remove max-width constraint so filter bar fills the full content area width. In `.filters-container`, remove `max-width: 1600px` and `margin: 0 auto`. The `padding: 0 2rem` stays:
```css
/* BEFORE */
.filters-container {
  max-width: 1600px;
  margin: 0 auto;
  padding: 0 2rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}

/* AFTER */
.filters-container {
  padding: 0 2rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}
```

---

## Step 2 — ProfileMenu.vue

**File:** `client/src/components/ProfileMenu.vue`

The component currently uses `<script setup>`. Add a `placement` prop so the dropdown can open upward when the component is placed at the bottom of the sidebar.

**Add the prop** (add after the existing `defineEmits` line):
```js
const props = defineProps({
  placement: {
    type: String,
    default: 'down'
  }
})
```

**Update the dropdown template** — bind a conditional class:
```html
<!-- BEFORE -->
<div v-if="isDropdownOpen" class="dropdown-menu">

<!-- AFTER -->
<div v-if="isDropdownOpen" class="dropdown-menu" :class="{ 'dropdown-up': props.placement === 'up' }">
```

**Add the upward CSS rule** to the `<style scoped>` block:
```css
/* Opens upward and left-aligned — used when component is in sidebar footer */
.dropdown-menu.dropdown-up {
  top: auto;
  bottom: calc(100% + 0.5rem);
  right: auto;
  left: 0;
}
```

This change is backward-compatible: omitting the prop (or passing `placement="down"`) preserves the existing downward-opening behavior.

---

## Step 3 — LanguageSwitcher.vue

**File:** `client/src/components/LanguageSwitcher.vue`

The component currently uses `<script setup>`. Apply the same `placement` prop pattern as ProfileMenu.

**Add the prop:**
```js
const props = defineProps({
  placement: {
    type: String,
    default: 'down'
  }
})
```

**Update the dropdown template:**
```html
<!-- BEFORE -->
<div v-if="isDropdownOpen" class="dropdown-menu">

<!-- AFTER -->
<div v-if="isDropdownOpen" class="dropdown-menu" :class="{ 'dropdown-up': props.placement === 'up' }">
```

**Add the upward CSS rule** to `<style scoped>`:
```css
.dropdown-menu.dropdown-up {
  top: auto;
  bottom: calc(100% + 0.5rem);
  right: auto;
  left: 0;
}
```

---

## Step 4 — App.vue

**File:** `client/src/App.vue`

This is the primary change. The `<script>` block is **unchanged**. Replace the `<template>` and the entire `<style>` block.

### New `<template>`

Replace the entire `<template>` with the following. Note that the `<script>` imports and modal logic are unchanged — all event bindings on `ProfileMenu`, `ProfileDetailsModal`, and `TasksModal` must be preserved exactly as they were:

```html
<template>
  <div class="app">
    <aside class="sidebar">
      <div class="sidebar-header">
        <div class="sidebar-logo">
          <h1>{{ t('nav.companyName') }}</h1>
          <span class="sidebar-subtitle">{{ t('nav.subtitle') }}</span>
        </div>
      </div>

      <nav class="sidebar-nav">
        <router-link to="/" class="nav-item" :class="{ active: $route.path === '/' }">
          <!-- Dashboard: grid of 4 squares -->
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <rect x="2" y="2" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/>
            <rect x="10" y="2" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/>
            <rect x="2" y="10" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/>
            <rect x="10" y="10" width="6" height="6" rx="1" stroke="currentColor" stroke-width="1.5"/>
          </svg>
          <span>{{ t('nav.overview') }}</span>
        </router-link>

        <router-link to="/inventory" class="nav-item" :class="{ active: $route.path === '/inventory' }">
          <!-- Inventory: 3D box / package -->
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <path d="M15 6L9 3L3 6M15 6L9 9M15 6V12L9 15M9 9L3 6M9 9V15M3 6V12L9 15" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <span>{{ t('nav.inventory') }}</span>
        </router-link>

        <router-link to="/orders" class="nav-item" :class="{ active: $route.path === '/orders' }">
          <!-- Orders: clipboard with lines -->
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <path d="M12 3H14C14.5523 3 15 3.44772 15 4V15C15 15.5523 14.5523 16 14 16H4C3.44772 16 3 15.5523 3 15V4C3 3.44772 3.44772 3 4 3H6" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            <path d="M7 3H11V5H7V3Z" stroke="currentColor" stroke-width="1.5"/>
            <path d="M6 9H12M6 12H10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span>{{ t('nav.orders') }}</span>
        </router-link>

        <router-link to="/spending" class="nav-item" :class="{ active: $route.path === '/spending' }">
          <!-- Finance: bar chart -->
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <path d="M3 14V10M7 14V7M11 14V4M15 14V10" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span>{{ t('nav.finance') }}</span>
        </router-link>

        <router-link to="/demand" class="nav-item" :class="{ active: $route.path === '/demand' }">
          <!-- Demand Forecast: trending up arrow -->
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <path d="M2 12L7 7L11 11L16 5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M13 5H16V8" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
          <span>{{ t('nav.demandForecast') }}</span>
        </router-link>

        <router-link to="/reports" class="nav-item" :class="{ active: $route.path === '/reports' }">
          <!-- Reports: document with lines -->
          <svg width="18" height="18" viewBox="0 0 18 18" fill="none">
            <path d="M11 2H5C4.44772 2 4 2.44772 4 3V15C4 15.5523 4.44772 16 5 16H13C13.5523 16 14 15.5523 14 15V5L11 2Z" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            <path d="M11 2V5H14" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
            <path d="M7 9H11M7 12H11" stroke="currentColor" stroke-width="1.5" stroke-linecap="round"/>
          </svg>
          <span>Reports</span>
        </router-link>
      </nav>

      <div class="sidebar-footer">
        <LanguageSwitcher placement="up" />
        <ProfileMenu
          placement="up"
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </div>
    </aside>

    <div class="app-body">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>
```

### `<style>` Block Changes

The `<style>` block is **unscoped** and serves as the global stylesheet for the whole app. Make these targeted changes:

**REMOVE these rule blocks entirely** (they are top-nav specific):
- `.top-nav { ... }`
- `.nav-container { ... }`
- `.nav-container > .nav-tabs { ... }`
- `.nav-container > .language-switcher { ... }`
- `.logo { ... }`
- `.logo h1 { ... }`
- `.subtitle { ... }`
- `.nav-tabs { ... }`
- `.nav-tabs a { ... }`
- `.nav-tabs a:hover { ... }`
- `.nav-tabs a.active { ... }`
- `.nav-tabs a.active::after { ... }`

**UPDATE** `.app`:
```css
.app {
  display: flex;
  flex-direction: row;
  min-height: 100vh;
}
```

**UPDATE** `.main-content` (remove max-width centering — the sidebar already constrains the layout):
```css
.main-content {
  flex: 1;
  padding: 1.5rem 2rem;
}
```

**ADD** these new rules for the sidebar layout:
```css
/* ── Sidebar ─────────────────────────────────────────── */
.sidebar {
  width: 240px;
  min-width: 240px;
  background: #0f172a;
  display: flex;
  flex-direction: column;
  position: fixed;
  top: 0;
  left: 0;
  height: 100vh;
  z-index: 100;
  overflow: hidden;
}

.sidebar-header {
  padding: 1.375rem 1.25rem 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
  flex-shrink: 0;
}

.sidebar-logo h1 {
  font-size: 1.063rem;
  font-weight: 700;
  color: #ffffff;
  letter-spacing: -0.02em;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-subtitle {
  font-size: 0.75rem;
  color: #475569;
  font-weight: 400;
  display: block;
  margin-top: 0.2rem;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-nav {
  flex: 1;
  padding: 0.625rem 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  overflow-y: auto;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.625rem 0.875rem;
  border-radius: 7px;
  color: #94a3b8;
  text-decoration: none;
  font-size: 0.875rem;
  font-weight: 500;
  transition: background 0.15s ease, color 0.15s ease;
  white-space: nowrap;
}

.nav-item:hover {
  background: rgba(255, 255, 255, 0.06);
  color: #e2e8f0;
}

.nav-item.active {
  background: rgba(37, 99, 235, 0.18);
  color: #60a5fa;
}

.nav-item svg {
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.sidebar-footer {
  padding: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.07);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex-shrink: 0;
}

/* Override white button styles for components sitting on the dark sidebar */
.sidebar-footer .profile-button,
.sidebar-footer .language-button {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(255, 255, 255, 0.1);
  color: #94a3b8;
  width: 100%;
  justify-content: flex-start;
}

.sidebar-footer .profile-button:hover,
.sidebar-footer .language-button:hover {
  background: rgba(255, 255, 255, 0.09);
  border-color: rgba(255, 255, 255, 0.18);
  color: #e2e8f0;
}

.sidebar-footer .profile-name,
.sidebar-footer .language-label {
  color: #94a3b8;
}

.sidebar-footer .profile-button:hover .profile-name,
.sidebar-footer .language-button:hover .language-label {
  color: #e2e8f0;
}

/* ── App body (content area to the right of sidebar) ── */
.app-body {
  flex: 1;
  margin-left: 240px;
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  min-width: 0; /* prevents flex child overflow with wide tables */
}
```

---

## SVG Icon Reference

All icons use `stroke="currentColor"` with `stroke-width="1.5"` and `viewBox="0 0 18 18"` to match the existing icon style in the codebase. They are already embedded in the template above. For reference:

| Route | Icon description |
|---|---|
| `/` Dashboard | 4-square grid |
| `/inventory` | 3D box / package wireframe |
| `/orders` | Clipboard with list lines |
| `/spending` | Vertical bar chart (4 bars) |
| `/demand` | Trending-up arrow with arrowhead |
| `/reports` | Document with corner fold and 2 lines |

---

## Design Tokens

Colors used in sidebar rules (from the existing design system):

| Token | Value | Usage |
|---|---|---|
| Sidebar background | `#0f172a` | `.sidebar` background |
| Nav text inactive | `#94a3b8` | `.nav-item` default color |
| Nav text hover | `#e2e8f0` | `.nav-item:hover` color |
| Nav active color | `#60a5fa` | `.nav-item.active` color |
| Nav active bg | `rgba(37,99,235,0.18)` | `.nav-item.active` background |
| Nav hover bg | `rgba(255,255,255,0.06)` | `.nav-item:hover` background |
| Sidebar border | `rgba(255,255,255,0.07)` | Header/footer dividers |
| Subtitle text | `#475569` | `.sidebar-subtitle` |
| Page background | `#f8fafc` | `body` — unchanged |
| Accent blue | `#2563eb` | Existing system value |

---

## Execution Checklist

Execute in this exact order (each step must be delegated to `vue-expert`):

- [ ] **1.** Modify `client/src/components/FilterBar.vue`
  - Change `top: 70px` → `top: 0` in `.filters-bar`
  - Remove `max-width: 1600px` and `margin: 0 auto` from `.filters-container`

- [ ] **2.** Modify `client/src/components/ProfileMenu.vue`
  - Add `placement` prop (default: `'down'`)
  - Add `:class="{ 'dropdown-up': props.placement === 'up' }"` to `.dropdown-menu`
  - Add `.dropdown-menu.dropdown-up { top: auto; bottom: calc(100% + 0.5rem); right: auto; left: 0; }` to scoped styles

- [ ] **3.** Modify `client/src/components/LanguageSwitcher.vue`
  - Same `placement` prop addition
  - Same `:class` binding on `.dropdown-menu`
  - Same `.dropdown-menu.dropdown-up` CSS rule

- [ ] **4.** Modify `client/src/App.vue`
  - Replace `<template>` with sidebar layout (preserve all modal bindings exactly)
  - Remove top-nav CSS rules
  - Update `.app` to `flex-direction: row`
  - Update `.main-content` (remove max-width)
  - Add all new sidebar CSS rules

- [ ] **5.** Verify in browser at `http://localhost:3000`
  - Sidebar is visible on the left, no top nav bar
  - All 6 nav links work and show active highlight
  - FilterBar sticks to top of content area
  - ProfileMenu dropdown opens upward without clipping
  - LanguageSwitcher dropdown opens upward without clipping
  - Page content scrolls independently from sidebar
