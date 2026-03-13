# Design Patterns Reference

## Gradient Recipes

### Hero Background (Dark)
```css
bg-gradient-to-br from-gray-950 via-gray-900 to-gray-950
```
With orbs:
```vue
<div class="absolute top-0 left-1/4 w-[600px] h-[600px] bg-primary-500/15 rounded-full blur-3xl" />
<div class="absolute bottom-0 right-1/3 w-[500px] h-[500px] bg-accent-500/10 rounded-full blur-3xl" />
```

### Light Section
```css
bg-gradient-to-b from-white via-gray-50/50 to-white
```

### Card Hover Glow
```css
hover:shadow-[0_0_40px_-10px_rgba(var(--color-primary-500),0.3)]
transition-shadow duration-500
```

### Text Gradient
```html
<span class="bg-gradient-to-r from-primary-500 to-accent-500 bg-clip-text text-transparent">
  gradient text
</span>
```

### Mesh Gradient (advanced)
```css
bg-[radial-gradient(at_40%_20%,var(--color-primary-500)_0,transparent_50%),
    radial-gradient(at_80%_0%,var(--color-accent-500)_0,transparent_50%),
    radial-gradient(at_0%_50%,var(--color-secondary-500)_0,transparent_50%)]
```

## Glass Effect Recipes

### Basic Glass
```css
backdrop-blur-xl bg-white/70 dark:bg-gray-900/70 border border-white/20
```

### Elevated Glass
```css
backdrop-blur-2xl bg-white/80 dark:bg-gray-900/80 
border border-white/30 shadow-2xl shadow-black/10
```

### Glass Button
```css
backdrop-blur-md bg-white/10 border border-white/20 
hover:bg-white/20 transition-colors
```

## Animation Patterns

### Fade Up (on scroll)
```css
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(20px); }
  to { opacity: 1; transform: translateY(0); }
}
.animate-fade-up { animation: fadeUp 0.6s ease-out forwards; }
```

### Stagger Children
```vue
<div v-for="(item, i) in items" :key="i"
  :style="{ animationDelay: `${i * 100}ms` }"
  class="animate-fade-up opacity-0">
```

### Scale on Hover (cards)
```css
hover:scale-[1.02] transition-transform duration-300
```

### Parallax Orb (subtle)
```css
/* Move slightly on scroll via JS or CSS */
@keyframes float {
  0%, 100% { transform: translateY(0) scale(1); }
  50% { transform: translateY(-20px) scale(1.05); }
}
.animate-float { animation: float 8s ease-in-out infinite; }
```

## Layout Patterns

### Alternating Feature Rows
```vue
<div v-for="(f, i) in features" :key="f.title"
  class="grid md:grid-cols-2 gap-12 items-center"
  :class="{ 'md:flex-row-reverse': i % 2 !== 0 }">
  <!-- Text side -->
  <!-- Image/mockup side -->
</div>
```

### Stats Bar (pattern breaker)
```vue
<div class="grid grid-cols-2 md:grid-cols-4 gap-8 py-16 border-y border-gray-200 dark:border-gray-800">
  <div v-for="stat in stats" :key="stat.label" class="text-center">
    <p class="text-4xl font-bold">{{ stat.value }}</p>
    <p class="text-sm text-gray-500 mt-1">{{ stat.label }}</p>
  </div>
</div>
```

### Full-bleed Section
```vue
<div class="relative left-1/2 right-1/2 -mx-[50vw] w-screen">
  <!-- Full viewport width content -->
</div>
```

## Spacing System

| Context | Value |
|---------|-------|
| Section vertical padding | `py-16 md:py-24 lg:py-32` |
| Container horizontal | `px-4 md:px-6 lg:px-8` |
| Grid gap | `gap-6 md:gap-8` |
| Card padding | `p-6 md:p-8` |
| Stack gap (vertical) | `space-y-4` or `gap-4 flex-col` |
| Tight elements | `-mt-2` (pull up) |

## Color Opacity Patterns

Don't create new colors. Use opacity modifiers:
- Subtle: `bg-primary-500/10`
- Medium: `bg-primary-500/20`
- Strong: `bg-primary-500/30`
- Text muted: `text-gray-600 dark:text-gray-400`
- Border subtle: `border-gray-200 dark:border-gray-800`
