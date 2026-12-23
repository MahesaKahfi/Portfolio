<script setup>
const contacts = [
  {
    label: 'Email',
    value: 'Mahesakahfi2609@gmail.com',
    href: 'mailto:Mahesakahfi2609@gmail.com',
    external: false,
  },
  {
    label: 'LinkedIn',
    value: 'linkedin.com/in/mahesa-kahfi',
    href: 'https://www.linkedin.com/in/mahesa-kahfi/',
    external: true,
  },
  {
    label: 'GitHub',
    value: 'github.com/MahesaKahfi',
    href: 'https://github.com/MahesaKahfi',
    external: true,
  },
  {
    label: 'Instagram',
    value: '@mahesa_kahfi',
    href: 'https://www.instagram.com/mahesa_kahfi/',
    external: true,
  },
  {
    label: 'Resume',
    value: 'View CV (PDF)',
    href: '/CV_MAHESA KAHFI.pdf',
    external: true,
  },
  {
    label: 'Location',
    value: 'Jakarta, Indonesia',
  },
]
</script>

<template>
  <section id="contact" class="px-6 py-20 max-w-5xl mx-auto border-t border-muted/10">
    <h2 class="text-2xl font-semibold text-ink mb-3">Contact</h2>

    <p class="max-w-lg text-sm leading-relaxed text-ink/70 mb-8">
      I'm open to internship, junior developer, and collaboration opportunities. Feel free to reach
      out via email or check out my work on GitHub.
    </p>

    <ul class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
      <li v-for="item in contacts" :key="item.label">
        <a
          v-if="item.href"
          :href="item.href"
          :target="item.external ? '_blank' : undefined"
          :rel="item.external ? 'noopener' : undefined"
          class="block h-full border border-muted/30 rounded-lg p-5 bg-white hover:border-primary transition-colors group"
        >
          <span class="block text-xs text-muted mb-1">{{ item.label }}</span>
          <span class="text-sm font-medium text-ink group-hover:text-primary transition-colors">
            {{ item.value }}
          </span>
        </a>
        <div
          v-else
          class="block h-full border border-muted/30 rounded-lg p-5 bg-white"
        >
          <span class="block text-xs text-muted mb-1">{{ item.label }}</span>
          <span class="text-sm font-medium text-ink">{{ item.value }}</span>
        </div>
      </li>
    </ul>
  </section>
</template>
