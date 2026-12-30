<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue'
import { RouterLink } from 'vue-router'

interface RegistryPackage {
  id: string
  scope?: string
  name: string
  version: string
  description: string
  author?: string
  categories: string[]
  downloadsTotal: number
  verified: boolean
  license?: string
  repositoryUrl?: string
  updatedAt?: string
}

interface RawPackage {
  id?: string | number
  scope?: string
  name?: string
  latest_version?: string
  version?: string
  description?: string
  author?: string
  publisher?: string
  categories?: string[]
  tags?: string[]
  downloads_total?: number
  downloads?: number
  verified?: boolean
  license?: string
  repository_url?: string
  repository?: string
  updated_at?: string
}

const API_BASE = (import.meta.env.VITE_EVENTHUB_API_URL as string | undefined)?.replace(/\/+$/, '') || '/api/eventhub'

const packages = ref<RegistryPackage[]>([])
const total = ref(0)
const page = ref(1)
const pageSize = 18
const loading = ref(true)
const error = ref<string | null>(null)
const searchQuery = ref('')
const selectedCategory = ref('all')
const copiedCoord = ref<string | null>(null)
const cliCopied = ref(false)

let debounceTimer: ReturnType<typeof setTimeout> | null = null
let activeController: AbortController | null = null

const categories = ['all', 'extract', 'transform', 'ai', 'validate', 'load', 'notify']

function safeExternalUrl(raw?: string): string | undefined {
  if (!raw) return undefined
  try {
    const parsed = new URL(raw)
    if (parsed.protocol === 'https:' || parsed.protocol === 'http:') {
      return parsed.toString()
    }
  } catch {
    /* ignore invalid URL */
  }
  return undefined
}

function normalizePackage(raw: RawPackage, idx: number): RegistryPackage {
  const name = raw.name || `package-${idx + 1}`
  return {
    id: String(raw.id ?? `${raw.scope ?? ''}:${name}`),
    scope: raw.scope || undefined,
    name,
    version: raw.latest_version || raw.version || 'latest',
    description: raw.description || 'Published EventBase component for Volnux workflows.',
    author: raw.author || raw.publisher || undefined,
    categories: Array.isArray(raw.categories)
      ? raw.categories
      : Array.isArray(raw.tags)
        ? raw.tags
        : [],
    downloadsTotal: Number(raw.downloads_total ?? raw.downloads ?? 0) || 0,
    verified: Boolean(raw.verified),
    license: raw.license || undefined,
    repositoryUrl: safeExternalUrl(raw.repository_url || raw.repository),
    updatedAt: raw.updated_at || undefined,
  }
}

function formatCoordinate(pkg: RegistryPackage): string {
  const base = pkg.scope ? `${pkg.scope}/${pkg.name}` : pkg.name
  const ver = pkg.version.startsWith('v') || pkg.version === 'latest' ? pkg.version : `v${pkg.version}`
  return `hub:${base}@${ver}`
}

async function fetchPackages() {
  activeController?.abort()
  activeController = new AbortController()
  loading.value = true
  error.value = null

  try {
    const params = new URLSearchParams({
      page: String(page.value),
      page_size: String(pageSize),
    })
    const q = searchQuery.value.trim()
    if (q) params.set('q', q)
    if (selectedCategory.value !== 'all') params.set('category', selectedCategory.value)

    const res = await fetch(`${API_BASE}/packages?${params.toString()}`, {
      signal: activeController.signal,
      headers: { Accept: 'application/json' },
    })

    if (!res.ok) {
      throw new Error(`Registry responded with HTTP ${res.status}`)
    }

    const payload = (await res.json()) as {
      data?: RawPackage[]
      packages?: RawPackage[]
      meta?: { total?: number; page?: number; page_size?: number }
      total?: number
    }

    const rawList = Array.isArray(payload.data)
      ? payload.data
      : Array.isArray(payload.packages)
        ? payload.packages
        : []

    packages.value = rawList.map(normalizePackage)
    total.value = Number(payload.meta?.total ?? payload.total ?? rawList.length) || 0
  } catch (e) {
    if ((e as Error)?.name === 'AbortError') return
    error.value = e instanceof Error ? e.message : 'Unable to reach the EventHub registry.'
    packages.value = []
    total.value = 0
  } finally {
    loading.value = false
  }
}

const totalPages = computed(() => Math.max(1, Math.ceil(total.value / pageSize)))

function copyCoordinate(pkg: RegistryPackage) {
  const coord = formatCoordinate(pkg)
  void navigator.clipboard?.writeText(coord).then(() => {
    copiedCoord.value = pkg.id
    window.setTimeout(() => {
      if (copiedCoord.value === pkg.id) copiedCoord.value = null
    }, 1800)
  })
}

function copyPublishCmd() {
  void navigator.clipboard?.writeText('volnux eventhub login && volnux eventhub push').then(() => {
    cliCopied.value = true
    window.setTimeout(() => {
      cliCopied.value = false
    }, 1800)
  })
}

function prevPage() {
  if (page.value > 1) {
    page.value -= 1
    void fetchPackages()
  }
}

function nextPage() {
  if (page.value < totalPages.value) {
    page.value += 1
    void fetchPackages()
  }
}

watch(searchQuery, () => {
  if (debounceTimer) clearTimeout(debounceTimer)
  debounceTimer = setTimeout(() => {
    page.value = 1
    void fetchPackages()
  }, 250)
})

watch(selectedCategory, () => {
  page.value = 1
  void fetchPackages()
})

onMounted(() => {
  void fetchPackages()
})

onUnmounted(() => {
  if (debounceTimer) clearTimeout(debounceTimer)
  activeController?.abort()
})
</script>

<template>
  <main class="min-h-[75vh] bg-white text-zinc-950 dark:bg-zinc-950 dark:text-zinc-50">
    <!-- Header Band -->
    <section class="border-b border-zinc-200 dark:border-zinc-800/80">
      <div class="mx-auto max-w-6xl px-4 py-12 sm:px-6 sm:py-16 lg:px-8">
        <!-- Breadcrumb -->
        <nav class="mb-6 flex items-center gap-2 font-mono text-xs text-zinc-500 dark:text-zinc-400" aria-label="Breadcrumb">
          <RouterLink to="/products/eventhub" class="transition-colors hover:text-zinc-950 dark:hover:text-zinc-100">
            EventHub
          </RouterLink>
          <span class="text-zinc-300 dark:text-zinc-700">/</span>
          <span class="text-zinc-900 dark:text-zinc-100">Browse Registry</span>
        </nav>

        <div class="flex flex-col justify-between gap-6 lg:flex-row lg:items-end">
          <div class="max-w-2xl">
            <div class="mb-4 inline-flex items-center gap-2 rounded-full border border-zinc-200 bg-zinc-50 px-3 py-1 text-xs font-medium text-zinc-700 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300">
              <span
                class="h-1.5 w-1.5 rounded-full"
                :class="error ? 'bg-red-500' : 'bg-emerald-500'"
              />
              <span>{{ error ? 'Registry offline' : 'Live EventHub Registry' }}</span>
            </div>
            <h1 class="text-3xl font-semibold tracking-tight text-zinc-950 dark:text-zinc-50 sm:text-4xl">
              Browse Registry
            </h1>
            <p class="mt-2.5 text-sm leading-relaxed text-zinc-600 dark:text-zinc-400 sm:text-base">
              Discover versioned <code class="rounded border border-zinc-200 bg-zinc-100 px-1.5 py-0.5 font-mono text-xs text-zinc-800 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-200">EventBase</code>
              packages published to EventHub and reference them directly in Pointy-lang workflows.
            </p>
          </div>

          <div class="flex items-center gap-2.5">
            <RouterLink
              to="/docs/eventhub"
              class="inline-flex h-9 items-center justify-center rounded-md border border-zinc-200 bg-white px-3.5 text-xs font-medium text-zinc-700 transition-colors hover:border-zinc-300 hover:bg-zinc-50 hover:text-zinc-950 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300 dark:hover:border-zinc-700 dark:hover:text-zinc-50"
            >
              Publishing docs
            </RouterLink>
            <RouterLink
              to="/products/eventhub"
              class="inline-flex h-9 items-center justify-center rounded-md border border-zinc-200 bg-white px-3.5 text-xs font-medium text-zinc-700 transition-colors hover:border-zinc-300 hover:bg-zinc-50 hover:text-zinc-950 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300 dark:hover:border-zinc-700 dark:hover:text-zinc-50"
            >
              ← EventHub overview
            </RouterLink>
          </div>
        </div>

        <!-- Search & Category Filters -->
        <div class="mt-8 flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
          <div class="relative w-full max-w-md">
            <svg
              class="pointer-events-none absolute left-3 top-1/2 h-4 w-4 -translate-y-1/2 text-zinc-400"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
            <input
              v-model="searchQuery"
              type="text"
              placeholder="Search packages by name, scope, or keyword..."
              aria-label="Search EventHub packages"
              class="h-10 w-full rounded-md border border-zinc-200 bg-zinc-50 pl-9 pr-3 text-sm text-zinc-950 placeholder:text-zinc-400 focus:border-zinc-400 focus:bg-white focus:outline-none dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-50 dark:placeholder:text-zinc-500 dark:focus:border-zinc-600 dark:focus:bg-zinc-950"
            />
          </div>

          <div class="flex flex-wrap items-center gap-1">
            <button
              v-for="cat in categories"
              :key="cat"
              type="button"
              class="rounded-md px-2.5 py-1.5 font-mono text-[11px] capitalize transition-colors"
              :class="
                selectedCategory === cat
                  ? 'bg-zinc-900 text-white dark:bg-zinc-100 dark:text-zinc-950'
                  : 'text-zinc-600 hover:bg-zinc-100 hover:text-zinc-950 dark:text-zinc-400 dark:hover:bg-zinc-900 dark:hover:text-zinc-100'
              "
              @click="selectedCategory = cat"
            >
              {{ cat }}
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- Results Band -->
    <section class="bg-zinc-50/60 py-12 dark:bg-zinc-900/30">
      <div class="mx-auto max-w-6xl px-4 sm:px-6 lg:px-8">
        <!-- Count bar -->
        <div class="mb-6 flex items-center justify-between font-mono text-xs text-zinc-500 dark:text-zinc-400">
          <span v-if="loading">Querying EventHub registry…</span>
          <span v-else-if="error">Connection error</span>
          <span v-else>{{ total }} {{ total === 1 ? 'package' : 'packages' }} found</span>
          <span>eventshub.duckdns.org</span>
        </div>

        <!-- Loading Skeleton -->
        <div v-if="loading" class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
          <div
            v-for="n in 6"
            :key="n"
            class="animate-pulse rounded-lg border border-zinc-200 bg-white p-5 dark:border-zinc-800 dark:bg-zinc-900/50"
          >
            <div class="mb-3 flex items-center justify-between">
              <div class="h-4 w-24 rounded bg-zinc-200 dark:bg-zinc-800" />
              <div class="h-4 w-12 rounded bg-zinc-100 dark:bg-zinc-800/70" />
            </div>
            <div class="mb-2 h-3.5 w-full rounded bg-zinc-100 dark:bg-zinc-800/70" />
            <div class="mb-5 h-3.5 w-2/3 rounded bg-zinc-100 dark:bg-zinc-800/70" />
            <div class="h-7 w-full rounded bg-zinc-100 dark:bg-zinc-800/60" />
          </div>
        </div>

        <!-- Error State -->
        <div
          v-else-if="error"
          class="rounded-lg border border-zinc-200 bg-white p-8 text-center dark:border-zinc-800 dark:bg-zinc-900/50"
        >
          <p class="font-mono text-xs uppercase tracking-wider text-red-600 dark:text-red-400">Registry unavailable</p>
          <h2 class="mt-2 text-base font-semibold text-zinc-950 dark:text-zinc-50">
            Could not load packages from EventHub
          </h2>
          <p class="mx-auto mt-1.5 max-w-md text-sm text-zinc-600 dark:text-zinc-400">
            {{ error }}
          </p>
          <button
            type="button"
            class="mt-5 inline-flex h-9 items-center justify-center rounded-md bg-zinc-900 px-4 text-xs font-medium text-white transition-colors hover:bg-zinc-800 dark:bg-zinc-100 dark:text-zinc-950 dark:hover:bg-white"
            @click="fetchPackages"
          >
            Retry
          </button>
        </div>

        <!-- Empty State -->
        <div
          v-else-if="packages.length === 0"
          class="rounded-lg border border-zinc-200 bg-white p-8 sm:p-10 dark:border-zinc-800 dark:bg-zinc-900/50"
        >
          <div class="mx-auto max-w-lg text-center">
            <p class="font-mono text-[11px] uppercase tracking-wider text-zinc-400 dark:text-zinc-500">
              {{ searchQuery || selectedCategory !== 'all' ? 'No matches' : 'Registry ready' }}
            </p>
            <h2 class="mt-2 text-lg font-semibold text-zinc-950 dark:text-zinc-50">
              {{
                searchQuery || selectedCategory !== 'all'
                  ? 'No packages match your current filter'
                  : 'No public packages published yet'
              }}
            </h2>
            <p class="mt-2 text-sm leading-relaxed text-zinc-600 dark:text-zinc-400">
              {{
                searchQuery || selectedCategory !== 'all'
                  ? 'Try clearing your search query or switching back to All categories.'
                  : 'EventHub is online and connected. Publish your first EventBase package from the Volnux CLI and it will appear here immediately.'
              }}
            </p>

            <div v-if="searchQuery || selectedCategory !== 'all'" class="mt-6">
              <button
                type="button"
                class="inline-flex h-9 items-center justify-center rounded-md bg-zinc-900 px-4 text-xs font-medium text-white transition-colors hover:bg-zinc-800 dark:bg-zinc-100 dark:text-zinc-950 dark:hover:bg-white"
                @click="searchQuery = ''; selectedCategory = 'all'"
              >
                Reset filters
              </button>
            </div>

            <div v-else class="mt-6">
              <div class="inline-flex max-w-full items-center gap-3 overflow-x-auto rounded-md border border-zinc-200 bg-zinc-50 px-3.5 py-2 font-mono text-xs text-zinc-800 dark:border-zinc-800 dark:bg-zinc-950 dark:text-zinc-200">
                <span class="select-none text-zinc-400">$</span>
                <span>volnux eventhub login &amp;&amp; volnux eventhub push</span>
                <button
                  type="button"
                  class="rounded px-1.5 py-0.5 text-[11px] transition-colors"
                  :class="cliCopied ? 'text-emerald-600 dark:text-emerald-400' : 'text-zinc-500 hover:text-zinc-950 dark:hover:text-zinc-100'"
                  @click="copyPublishCmd"
                >
                  {{ cliCopied ? 'Copied' : 'Copy' }}
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Live Packages Grid -->
        <div v-else>
          <div class="grid gap-4 sm:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="pkg in packages"
              :key="pkg.id"
              class="flex flex-col justify-between rounded-lg border border-zinc-200 bg-white p-5 transition-colors hover:border-zinc-300 dark:border-zinc-800 dark:bg-zinc-900/50 dark:hover:border-zinc-700"
            >
              <div>
                <div class="mb-2 flex items-start justify-between gap-2">
                  <div class="min-w-0">
                    <div v-if="pkg.scope" class="font-mono text-[11px] text-zinc-400 dark:text-zinc-500">
                      {{ pkg.scope }}
                    </div>
                    <h2 class="truncate text-sm font-semibold text-zinc-950 dark:text-zinc-50">
                      {{ pkg.name }}
                    </h2>
                  </div>
                  <span class="shrink-0 rounded border border-zinc-200 bg-zinc-50 px-2 py-0.5 font-mono text-[10px] text-zinc-600 dark:border-zinc-700 dark:bg-zinc-800 dark:text-zinc-300">
                    {{ pkg.version }}
                  </span>
                </div>

                <p class="mb-4 line-clamp-2 text-[13px] leading-relaxed text-zinc-600 dark:text-zinc-400">
                  {{ pkg.description }}
                </p>

                <div v-if="pkg.categories.length" class="mb-4 flex flex-wrap gap-1.5">
                  <span
                    v-for="tag in pkg.categories.slice(0, 3)"
                    :key="tag"
                    class="rounded border border-zinc-200 bg-zinc-50 px-2 py-0.5 font-mono text-[10px] text-zinc-500 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-400"
                  >
                    {{ tag }}
                  </span>
                </div>
              </div>

              <div class="space-y-2.5 border-t border-zinc-100 pt-3 dark:border-zinc-800/80">
                <button
                  type="button"
                  class="flex w-full items-center justify-between gap-2 rounded-md border border-zinc-200 bg-zinc-50 px-2.5 py-1.5 font-mono text-[11px] text-zinc-700 transition-colors hover:border-zinc-300 hover:bg-zinc-100 dark:border-zinc-800 dark:bg-zinc-950 dark:text-zinc-300 dark:hover:border-zinc-700"
                  @click="copyCoordinate(pkg)"
                >
                  <span class="truncate">{{ formatCoordinate(pkg) }}</span>
                  <span
                    class="shrink-0 text-[10px]"
                    :class="copiedCoord === pkg.id ? 'text-emerald-600 dark:text-emerald-400' : 'text-zinc-400'"
                  >
                    {{ copiedCoord === pkg.id ? 'Copied' : 'Copy' }}
                  </span>
                </button>

                <div class="flex items-center justify-between font-mono text-[11px] text-zinc-400 dark:text-zinc-500">
                  <span class="inline-flex items-center gap-1.5">
                    <span class="h-1.5 w-1.5 rounded-full bg-emerald-500" />
                    {{ pkg.verified ? 'Verified' : pkg.license || 'Published' }}
                  </span>
                  <div class="flex items-center gap-3">
                    <span v-if="pkg.downloadsTotal > 0">{{ pkg.downloadsTotal.toLocaleString() }} pulls</span>
                    <a
                      v-if="pkg.repositoryUrl"
                      :href="pkg.repositoryUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="text-zinc-600 hover:text-zinc-950 dark:text-zinc-400 dark:hover:text-zinc-100"
                    >
                      Source ↗
                    </a>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Pagination -->
          <div v-if="totalPages > 1" class="mt-8 flex items-center justify-between">
            <button
              type="button"
              :disabled="page <= 1"
              class="inline-flex h-9 items-center rounded-md border border-zinc-200 bg-white px-3.5 text-xs font-medium text-zinc-700 transition-colors hover:bg-zinc-50 disabled:cursor-not-allowed disabled:opacity-40 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300"
              @click="prevPage"
            >
              ← Previous
            </button>
            <span class="font-mono text-xs text-zinc-500 dark:text-zinc-400">
              Page {{ page }} of {{ totalPages }}
            </span>
            <button
              type="button"
              :disabled="page >= totalPages"
              class="inline-flex h-9 items-center rounded-md border border-zinc-200 bg-white px-3.5 text-xs font-medium text-zinc-700 transition-colors hover:bg-zinc-50 disabled:cursor-not-allowed disabled:opacity-40 dark:border-zinc-800 dark:bg-zinc-900 dark:text-zinc-300"
              @click="nextPage"
            >
              Next →
            </button>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>
