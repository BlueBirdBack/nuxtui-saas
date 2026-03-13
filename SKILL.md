---
name: nuxtui-saas
description: "Build premium SaaS landing pages and UIs with Nuxt 3 + Nuxt UI. Steals design patterns from top App Store screenshots: typography scale, gradient systems, copywriting frameworks, visual rhythm. Use when building SaaS landing pages, marketing sites, pricing pages, feature showcases, or any premium Vue/Nuxt frontend. Triggers on nuxt, nuxtui, saas, landing page, marketing site, pricing page, feature page."
---

# Nuxt UI SaaS Builder

## Core Principle

**SaaS pages are advertisements, not documentation.** Every section sells one idea. If you're listing features, you're doing it wrong — you're selling a *feeling*, an *outcome*, or killing a *pain point*.

## Step 1: Ask Before Building

Do NOT proceed until you have answers:

1. **Product** — What does it do? One sentence.
2. **Target user** — Who's this for?
3. **Core value prop** — The #1 reason someone pays
4. **Style direction** — Examples: warm/organic, dark/moody, clean/minimal, bold/colorful, gradient-heavy
5. **Brand colors** — Primary, accent, background preference
6. **Pages needed** — Landing? Pricing? Dashboard? Feature pages?

Derived (do NOT ask):
- Gradient direction and palette from brand colors
- Dark vs light sections based on style
- Typography weight/tracking from brand personality

## Step 2: Scaffold Nuxt Project

```bash
npx nuxi@latest init my-saas --packageManager pnpm
cd my-saas
pnpm add @nuxt/ui @nuxtjs/google-fonts
```

### nuxt.config.ts

```ts
export default defineNuxtConfig({
  modules: ['@nuxt/ui', '@nuxtjs/google-fonts'],
  googleFonts: {
    families: { 'Inter': [400, 500, 600, 700, 800] }
  },
  ui: { icons: ['heroicons', 'phosphor'] }
})
```

## Step 3: Typography Scale

All sizing viewport-relative. Never hardcoded px for headings.

| Element | Size | Weight | Tracking |
|---------|------|--------|----------|
| Eyebrow/label | `text-xs md:text-sm` | 600 | `tracking-wider uppercase` |
| Section headline | `text-3xl md:text-5xl lg:text-6xl` | 700 | `tracking-tight` |
| Hero headline | `text-5xl md:text-7xl lg:text-8xl` | 800 | `tracking-tighter` |
| Body | `text-base md:text-lg` | 400 | default |
| Small/muted | `text-sm` | 400 | default |

Line heights:
- Headlines: `leading-none` or `leading-tight`
- Body: `leading-relaxed`
- Eyebrow: `leading-normal`

## Step 4: Gradient System

Never plain white/black backgrounds. Always gradients.

### Default Palette (derive from brand colors)

```ts
// composables/useTheme.ts
export const useTheme = () => ({
  // Light section
  bgLight: 'bg-gradient-to-b from-white via-gray-50 to-white',
  // Dark section
  bgDark: 'bg-gradient-to-b from-gray-950 via-gray-900 to-gray-950',
  // Accent glow
  glowPrimary: 'bg-[radial-gradient(ellipse_at_top,_var(--tw-gradient-stops))]',
  // Glass effect
  glass: 'backdrop-blur-xl bg-white/70 dark:bg-gray-900/70 border border-white/20',
})
```

### Decorative Elements

Add subtle depth with positioned elements:
- **Gradient orbs**: Absolute-positioned blurred divs behind content
- **Grid pattern**: Subtle `bg-[image:repeating-linear-gradient(...)]`
- **Noise texture**: CSS `::after` with SVG noise filter

```vue
<!-- Decorative background -->
<div class="absolute inset-0 -z-10 overflow-hidden">
  <div class="absolute top-0 left-1/4 w-96 h-96 bg-primary-500/20 rounded-full blur-3xl" />
  <div class="absolute bottom-0 right-1/4 w-96 h-96 bg-accent-500/20 rounded-full blur-3xl" />
</div>
```

## Step 5: Copy Framework

### Three Approaches (pick one per section)

| Type | What it does | Example |
|------|-------------|---------|
| **Paint a moment** | User pictures themselves doing it | "Ship a feature before your coffee gets cold" |
| **State an outcome** | Life after using the product | "Every deploy just works" |
| **Kill a pain** | Name a problem, destroy it | "Stop debugging YAML at 2am" |

### Iron Rules

1. **One idea per headline.** Never join with "and."
2. **3-5 words per line.** Readable at a glance.
3. **Short words.** 1-2 syllables. No jargon.
4. **Line breaks intentional.** Use `<br>` for rhythm.

### What NEVER Works

- "AI-powered [thing]" (unless actually novel AI)
- Feature lists as headlines
- Two ideas joined by "and"
- Vague aspirational: "The future of X"

### Bad → Better

| Weak | Better |
|------|--------|
| "Streamline your workflow with AI-powered automation" | "Stop doing the same task twice" |
| "Collaborate seamlessly across teams" | "Everyone sees the same truth" |
| "Enterprise-grade security and compliance" | "Sleep through audits" |

## Step 6: Page Architecture

### File Structure

```
pages/
├── index.vue          # Landing
├── pricing.vue        # Pricing
└── features/
    └── [slug].vue     # Feature pages
components/
├── landing/
│   ├── Hero.vue
│   ├── SocialProof.vue
│   ├── FeatureGrid.vue
│   ├── Testimonials.vue
│   ├── Pricing.vue
│   └── CTA.vue
└── ui/
    ├── GradientOrb.vue
    ├── GlassCard.vue
    └── SectionDivider.vue
composables/
└── useTheme.ts
```

### Landing Page Section Order

| # | Section | Purpose |
|---|---------|---------|
| 1 | **Hero** | One headline + sub + CTA. This is all most people see. |
| 2 | **Social Proof** | Logos or "Trusted by X teams" |
| 3 | **Feature Grid** | 3-6 features, one idea each, alternating layouts |
| 4 | **Deep Dive** | One feature with screenshot/mockup |
| 5 | **Testimonials** | 2-3 quotes, real names and roles |
| 6 | **Pricing** | 3 tiers max, highlight middle |
| 7 | **FAQ** | Kill objections |
| 8 | **CTA** | Repeat hero CTA with urgency |

## Step 7: Component Patterns

### Hero

```vue
<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- Decorative -->
    <div class="absolute inset-0 -z-10">
      <div class="absolute top-1/4 left-1/3 w-[600px] h-[600px] bg-primary-500/15 rounded-full blur-3xl" />
    </div>

    <div class="container mx-auto px-6 text-center">
      <UBadge variant="subtle" size="lg" class="mb-6">
        ✨ {{ badge }}
      </UBadge>
      <h1 class="text-5xl md:text-7xl lg:text-8xl font-extrabold tracking-tighter leading-none">
        <span v-html="headline" />
      </h1>
      <p class="mt-6 text-lg md:text-xl text-gray-600 dark:text-gray-400 max-w-2xl mx-auto leading-relaxed">
        {{ sub }}
      </p>
      <div class="mt-10 flex gap-4 justify-center">
        <UButton size="xl" :label="ctaPrimary" />
        <UButton size="xl" variant="ghost" :label="ctaSecondary" trailing-icon="i-heroicons-arrow-right" />
      </div>
    </div>
  </section>
</template>
```

### Glass Card

```vue
<template>
  <div class="rounded-2xl backdrop-blur-xl bg-white/70 dark:bg-gray-900/70 border border-white/20 p-6 shadow-xl">
    <slot />
  </div>
</template>
```

### Feature Grid

```vue
<template>
  <section class="py-24 md:py-32">
    <div class="container mx-auto px-6">
      <p class="text-xs md:text-sm font-semibold tracking-wider uppercase text-primary-600">
        {{ eyebrow }}
      </p>
      <h2 class="mt-4 text-3xl md:text-5xl font-bold tracking-tight">
        {{ title }}
      </h2>
      <div class="mt-16 grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <GlassCard v-for="f in features" :key="f.title">
          <UIcon :name="f.icon" class="w-8 h-8 text-primary-500" />
          <h3 class="mt-4 text-xl font-semibold">{{ f.title }}</h3>
          <p class="mt-2 text-gray-600 dark:text-gray-400">{{ f.desc }}</p>
        </GlassCard>
      </div>
    </div>
  </section>
</template>
```

### Section Divider (light ↔ dark transition)

```vue
<template>
  <div class="relative h-32">
    <div class="absolute inset-0 bg-gradient-to-b from-transparent to-gray-950" />
  </div>
</template>
```

## Step 8: Visual Rhythm

### Rules

- **Never repeat the same section style consecutively.** Alternate full-width ↔ contained, light ↔ dark, text ↔ grid.
- **Every 3rd section should break the pattern.** Stats bar, testimonial carousel, or full-width image.
- **Use SectionDivider** between light/dark transitions.

### Layout Alternation

| Section | Background | Width | Layout |
|---------|-----------|-------|--------|
| Hero | Dark + gradient orbs | Full | Centered text |
| Social Proof | Light | Contained | Logo row |
| Features | Light | Contained | 3-col grid |
| Deep Dive | Dark | Full | 2-col (text + mockup) |
| Testimonials | Light | Contained | 2-col grid |
| Pricing | Dark | Contained | 3-col cards |
| CTA | Dark + gradient | Full | Centered text |

## Step 9: Nuxt UI Component Mapping

| Design Need | Nuxt UI Component |
|-------------|-------------------|
| Buttons | `UButton` (sizes: `xs`-`xl`, variants: `solid`/`outline`/`ghost`/`link`) |
| Cards | `UCard` or custom glass component |
| Badges/Pills | `UBadge` |
| Icons | `UIcon` with `heroicons` or `phosphor` |
| Tabs | `UTabs` |
| Accordion/FAQ | `UAccordion` |
| Modal | `UModal` / `USlideover` |
| Toast | `UNotification` / `useToast()` |
| Form inputs | `UInput`, `USelect`, `UTextarea` |
| Toggle | `UToggle` |
| Table | `UTable` |
| Navigation | `UNavigationBar` / `UDropdown` |
| Avatar | `UAvatar` |
| Progress | `UProgress` |
| Skeleton loading | `USkeleton` |

## Step 10: Responsive Breakpoints

Nuxt UI uses Tailwind defaults:

| Breakpoint | Prefix | Use for |
|-----------|--------|---------|
| `sm:` | 640px | Mobile landscape |
| `md:` | 768px | Tablet |
| `lg:` | 1024px | Desktop |
| `xl:` | 1280px | Wide desktop |
| `2xl:` | 1536px | Ultra-wide |

**Mobile-first always.** Write base styles for mobile, override up.

Common patterns:
- Grid: `grid-cols-1 md:grid-cols-2 lg:grid-cols-3`
- Text: `text-3xl md:text-5xl lg:text-6xl`
- Padding: `px-4 md:px-6 lg:px-8`
- Section spacing: `py-16 md:py-24 lg:py-32`

## Step 11: QA Gate

### Message Quality
- Every headline sells ONE idea
- First section (hero) communicates main benefit instantly
- "One second at arm's length" readability test

### Visual Quality
- No two consecutive sections look the same
- Decorative elements support, not distract
- Gradient orbs are visible but not overwhelming
- Light/dark transitions feel smooth

### Technical
- All text is readable (contrast ratio ≥ 4.5:1)
- Mobile layout is not an afterthought
- No horizontal overflow
- Favicon and meta tags set

## References

- **Design patterns**: See `references/design-patterns.md` for gradient recipes, animation patterns, and advanced layout tricks
- **Copy examples**: See `references/copy-examples.md` for headline templates and bad-to-good rewrites
- **Nuxt UI config**: See `references/nuxtui-config.md` for theming, dark mode, and customization
