<script setup>
const experience = [
  {
    company: 'PT Ghanem Solusindo Teknologi',
    period: 'Oct 2026 – Feb 2027',
    role: 'Junior Developer Intern',
  },
]

const education = [
  {
    school: 'Bina Nusantara University, Jakarta',
    period: 'Aug 2023 – Present',
    major: 'Computer Science',
  },
  {
    school: 'Hacktiv8, Jakarta',
    period: 'Aug 2022 – Dec 2022',
    major: 'Full Stack Development',
  },
  {
    school: 'Institut Teknologi Sepuluh Nopember, Surabaya',
    period: '2021 – 2022',
    major: 'Mechanical Engineering',
  },
  {
    school: 'SMA Al Izhar Pondok Labu, Jakarta',
    period: '2018 – 2021',
    major: 'Science',
  },
]

const activities = [
  {
    title: 'Al Izhar Football Team',
    period: '2018 – 2020',
    description: 'Participated in various tournaments representing SMA Al Izhar.',
  },
  {
    title: 'Al Izhar Photography Club',
    period: '2018 – 2019',
    description: 'Joined weekly photography hunting sessions.',
  },
]

const interests = [
  'Software Development',
  'Photography',
  'Hiking',
  'Reading',
  'Strategic Multiplayer Games',
  'Motorcycles',
]
</script>

<template>
  <section id="about" class="px-6 py-20 max-w-5xl mx-auto border-t border-muted/10">
    <h2 class="text-2xl font-semibold text-ink mb-8">About</h2>

    <div class="grid gap-8 lg:grid-cols-5">
      <div class="lg:col-span-2 flex flex-col gap-6">
        <div class="space-y-4 text-sm leading-relaxed text-ink/70">
          <p>
            I'm <span class="font-medium text-ink">Mahesa Kahfi</span>, an aspiring software
            engineer based in Jakarta, Indonesia, with a strong foundation in mathematics and
            logical reasoning.
          </p>
          <p>
            Driven to build technology that improves daily life, I combine technical curiosity with
            the adaptability gained from outdoor pursuits like hiking and photography. I'm a fast
            learner and disciplined problem-solver focused on human-centric software solutions.
          </p>
        </div>

        <dl class="grid grid-cols-2 gap-4 text-sm border-t border-muted/20 pt-5">
          <div>
            <dt class="text-xs text-muted mb-1">Location</dt>
            <dd class="font-medium text-ink">Jakarta, Indonesia</dd>
          </div>
          <div>
            <dt class="text-xs text-muted mb-1">Focus</dt>
            <dd class="font-medium text-ink">Full Stack Web Dev</dd>
          </div>
        </dl>

        <div>
          <h3 class="text-sm font-medium text-ink mb-3">Interests</h3>
          <ul class="flex flex-wrap gap-2">
            <li
              v-for="interest in interests"
              :key="interest"
              class="text-xs px-3 py-1 rounded-full border border-muted/30 text-ink/70"
            >
              {{ interest }}
            </li>
          </ul>
        </div>
      </div>

      <div class="lg:col-span-3 space-y-8">
        <div>
          <h3 class="text-sm font-medium text-ink mb-4">Experience</h3>
          <ul class="space-y-3">
            <li
              v-for="item in experience"
              :key="item.company"
              class="border border-muted/30 rounded-lg p-5 bg-white hover:border-primary transition-colors"
            >
              <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1 mb-1">
                <span class="font-medium text-ink">{{ item.company }}</span>
                <span class="text-xs text-primary shrink-0">{{ item.period }}</span>
              </div>
              <p class="text-sm text-ink/70">{{ item.role }}</p>
            </li>
          </ul>
        </div>

        <div>
          <h3 class="text-sm font-medium text-ink mb-4">Education</h3>
          <ul class="space-y-3">
            <li
              v-for="item in education"
              :key="item.school"
              class="border border-muted/30 rounded-lg p-5 bg-white hover:border-primary transition-colors"
            >
              <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-1 mb-1">
                <span class="font-medium text-ink">{{ item.school }}</span>
                <span class="text-xs text-primary shrink-0">{{ item.period }}</span>
              </div>
              <p class="text-sm text-ink/70">{{ item.major }}</p>
            </li>
          </ul>
        </div>

        <div>
          <h3 class="text-sm font-medium text-ink mb-4">Activities</h3>
          <ul class="grid gap-3 sm:grid-cols-2">
            <li
              v-for="activity in activities"
              :key="activity.title"
              class="border border-muted/30 rounded-lg p-5 bg-white hover:border-primary transition-colors"
            >
              <div class="flex items-start justify-between gap-2 mb-1">
                <span class="font-medium text-ink text-sm">{{ activity.title }}</span>
              </div>
              <p class="text-xs text-primary mb-2">{{ activity.period }}</p>
              <p class="text-sm text-ink/70">{{ activity.description }}</p>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>
