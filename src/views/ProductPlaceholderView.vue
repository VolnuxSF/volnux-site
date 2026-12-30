<script setup lang="ts">
import { RouterLink } from 'vue-router'

defineProps<{
  title: string
  blurb: string
}>()

const releases = [
  {
    version: 'v0.9.x',
    date: 'Active development',
    tag: 'Upcoming',
    items: [
      'Governance control-plane bridge with HMAC-signed wire protocol and replay protection',
      'EventHub CLI authentication (volnux eventhub login) and package publishing workflow',
      'Multi-cluster P2P mesh routing and human-in-the-loop (HITL) approval suspension',
      'PostgreSQL and SQLite persistence backends with sub-event checkpointing and batch execution',
    ],
  },
  {
    version: 'Pointy-lang v2.1',
    date: 'Core DSL',
    tag: 'Stable',
    items: [
      'Declarative streaming (|->), true parallelism (||), and cooperative concurrency groups ({})',
      'Meta-events (MAP, REDUCE, FILTER, BATCH, BROADCAST) with inline retry counts (* N)',
      'Registry-prefixed event references (pypi:, git:, hub:, local:) with semantic version pins',
    ],
  },
]
</script>

<template>
  <main class="min-h-[75vh] bg-white text-zinc-950 dark:bg-zinc-950 dark:text-zinc-50">
    <!-- Header Band -->
    <section class="border-b border-zinc-200 dark:border-zinc-800/80">
      <div class="mx-auto max-w-4xl px-4 py-16 sm:px-6 sm:py-20 lg:px-8">
        <div class="mb-5 inline-flex items-center gap-2 rounded-full border border-zinc-200 bg-zinc-50 px-3 py-1 text-xs font-medium text-zinc-700 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300">
          <span class="h-1.5 w-1.5 rounded-full bg-emerald-500" />
          <span>Volnux — Release History</span>
        </div>

        <h1 class="text-3xl font-semibold tracking-tight text-zinc-950 dark:text-zinc-50 sm:text-4xl">
          {{ title }}
        </h1>
        <p class="mt-3 max-w-2xl text-base leading-relaxed text-zinc-600 dark:text-zinc-400">
          {{ blurb }}
        </p>

        <div class="mt-6 flex flex-wrap gap-2.5">
          <a
            href="https://github.com/nshaibu/volnux/releases"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex h-9 items-center justify-center gap-2 rounded-md bg-zinc-900 px-4 text-xs font-medium text-white transition-colors hover:bg-zinc-800 dark:bg-zinc-100 dark:text-zinc-950 dark:hover:bg-white"
          >
            <span>GitHub Releases</span>
            <span aria-hidden="true">↗</span>
          </a>
          <RouterLink
            to="/docs"
            class="inline-flex h-9 items-center justify-center rounded-md border border-zinc-200 bg-white px-4 text-xs font-medium text-zinc-700 transition-colors hover:border-zinc-300 hover:bg-zinc-50 hover:text-zinc-950 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300 dark:hover:border-zinc-700 dark:hover:text-zinc-50"
          >
            Read the docs
          </RouterLink>
        </div>
      </div>
    </section>

    <!-- Release Entries -->
    <section class="bg-zinc-50/60 py-14 dark:bg-zinc-900/30">
      <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
        <div class="space-y-4">
          <article
            v-for="rel in releases"
            :key="rel.version"
            class="rounded-lg border border-zinc-200 bg-white p-6 dark:border-zinc-800 dark:bg-zinc-900/50"
          >
            <div class="mb-4 flex flex-wrap items-center justify-between gap-2 border-b border-zinc-100 pb-3 dark:border-zinc-800">
              <div class="flex items-center gap-2.5">
                <h2 class="font-mono text-base font-semibold text-zinc-950 dark:text-zinc-50">
                  {{ rel.version }}
                </h2>
                <span class="rounded border border-zinc-200 bg-zinc-50 px-2 py-0.5 font-mono text-[10px] uppercase tracking-wider text-zinc-600 dark:border-zinc-700 dark:bg-zinc-800 dark:text-zinc-300">
                  {{ rel.tag }}
                </span>
              </div>
              <span class="font-mono text-xs text-zinc-400 dark:text-zinc-500">{{ rel.date }}</span>
            </div>

            <ul class="space-y-2.5">
              <li
                v-for="item in rel.items"
                :key="item"
                class="flex items-start gap-2.5 text-sm leading-relaxed text-zinc-600 dark:text-zinc-400"
              >
                <span class="mt-2 h-1.5 w-1.5 shrink-0 rounded-full bg-zinc-400 dark:bg-zinc-600" />
                <span>{{ item }}</span>
              </li>
            </ul>
          </article>
        </div>
      </div>
    </section>
  </main>
</template>
