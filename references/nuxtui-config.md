# Nuxt UI Configuration Reference

## Theme Customization

### app.config.ts
```ts
export default defineAppConfig({
  ui: {
    primary: 'indigo',    // Primary color
    gray: 'slate',         // Gray palette
    strategy: 'merge',     // Merge with defaults
    
    // Component overrides
    button: {
      base: 'font-semibold',
      rounded: 'rounded-xl',
      size: {
        xl: 'text-lg px-8 py-4'
      }
    },
    card: {
      base: 'backdrop-blur-xl',
      rounded: 'rounded-2xl',
      background: 'bg-white/70 dark:bg-gray-900/70',
      ring: 'ring-1 ring-white/20',
      shadow: 'shadow-xl',
      body: { padding: 'p-6 md:p-8' }
    },
    badge: {
      base: 'font-medium',
      rounded: 'rounded-full',
      size: {
        lg: 'text-sm px-4 py-1.5'
      }
    }
  }
})
```

## Dark Mode

### Setup
```vue
<!-- layouts/default.vue -->
<script setup>
const colorMode = useColorMode()
</script>

<template>
  <div :class="{ 'dark': colorMode.value === 'dark' }">
    <UButton
      :icon="colorMode.value === 'dark' ? 'i-heroicons-sun' : 'i-heroicons-moon'"
      @click="colorMode.preference = colorMode.value === 'dark' ? 'light' : 'dark'"
    />
    <slot />
  </div>
</template>
```

### nuxt.config.ts
```ts
export default defineNuxtConfig({
  colorMode: {
    classSuffix: '',
    preference: 'system',
    fallback: 'light'
  }
})
```

## Available Colors

Primary options: `red`, `orange`, `amber`, `yellow`, `lime`, `green`, `emerald`, `teal`, `cyan`, `sky`, `blue`, `indigo`, `violet`, `purple`, `fuchsia`, `pink`, `rose`

Gray options: `slate`, `gray`, `zinc`, `neutral`, `stone`

## Common Config Patterns

### SaaS Landing Page
```ts
ui: {
  primary: 'indigo',
  gray: 'slate',
  button: {
    variant: {
      solid: 'bg-primary-600 hover:bg-primary-700 text-white shadow-lg shadow-primary-500/25'
    }
  }
}
```

### Bold/Vibrant
```ts
ui: {
  primary: 'violet',
  gray: 'zinc',
}
```

### Warm/Organic
```ts
ui: {
  primary: 'amber',
  gray: 'stone',
}
```

### Dark/Moody
```ts
ui: {
  primary: 'cyan',
  gray: 'slate',
  colorMode: {
    preference: 'dark'
  }
}
```

## Icon Sets

Configure in nuxt.config.ts:
```ts
ui: {
  icons: ['heroicons', 'phosphor', 'lucide', 'simple-icons']
}
```

Usage:
```vue
<UIcon name="i-heroicons-bolt" />
<UIcon name="i-ph-rocket-launch" />
<UIcon name="i-lucide-zap" />
<UIcon name="i-simple-icons-github" />
```

## Responsive Container

```vue
<div class="container mx-auto px-4 md:px-6 lg:px-8 max-w-7xl">
  <!-- Content -->
</div>
```

Max width guide:
- `max-w-5xl` → ~1024px (tight content)
- `max-w-6xl` → ~1152px (features)
- `max-w-7xl` → ~1280px (standard)
- `max-w-screen-xl` → ~1400px (wide)

## Slot Patterns

### Page with Navigation
```vue
<template>
  <div class="min-h-screen bg-white dark:bg-gray-950">
    <nav class="fixed top-0 w-full z-50 backdrop-blur-lg bg-white/80 dark:bg-gray-950/80 border-b border-gray-200 dark:border-gray-800">
      <div class="container mx-auto px-6 h-16 flex items-center justify-between">
        <!-- Logo + Nav -->
      </div>
    </nav>
    <main class="pt-16">
      <slot />
    </main>
  </div>
</template>
```
