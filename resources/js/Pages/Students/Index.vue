<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'
import { computed, ref } from 'vue'
import { usePage, Link, router } from '@inertiajs/vue3'

const page = usePage()
const q = ref('')

// Paginated students data from server
const studentsData = computed(() => page.props.students ?? { data: [], current_page: 1, last_page: 1, total: 0 })
const students = computed(() => studentsData.value.data ?? [])

// Pagination helpers
const currentPage = computed(() => studentsData.value.current_page ?? 1)
const lastPage = computed(() => studentsData.value.last_page ?? 1)
const total = computed(() => studentsData.value.total ?? 0)
const perPage = computed(() => studentsData.value.per_page ?? 15)
const from = computed(() => studentsData.value.from ?? 0)
const to = computed(() => studentsData.value.to ?? 0)

// Search - triggers server-side search
const search = () => {
  router.get(route('students.index'), { q: q.value }, { preserveState: true, replace: true })
}

const goToPage = (page) => {
  if (page < 1 || page > lastPage.value) return
  router.get(route('students.index'), { page, q: q.value }, { preserveState: true, replace: true })
}

const destroyStudent = (student) => {
  if (!confirm(`Are you sure you want to delete ${student.first_name} ${student.last_name}?`)) return

  router.delete(route('students.destroy', student), {
    preserveScroll: true,
    preserveState: true
  })
}

const goToEdit = (student) => {
  router.visit(route('students.edit', student))
}
</script>

<template>
  <AuthenticatedLayout>
    <div class="min-h-screen bg-gradient-to-b from-slate-50 to-white">
      <div class="mx-auto max-w-6xl px-4 py-10 sm:px-6 lg:px-8">

        <div class="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
          <div>
            <div class="inline-flex items-center gap-2">
              <span class="inline-flex h-9 w-9 items-center justify-center rounded-xl bg-emerald-600 text-white shadow-sm">
                🎓
              </span>
              <h1 class="text-2xl font-semibold tracking-tight text-slate-900">
                Student Records
              </h1>
            </div>
            <p class="mt-2 text-sm text-slate-600">
              Manage your students list and keep records up to date.
            </p>
          </div>

          <div class="flex flex-col gap-3 sm:flex-row sm:items-center">
            <div class="relative">
              <input
                v-model="q"
                @keyup.enter="search"
                type="text"
                placeholder="Search by name, email, or student no…"
                class="w-full rounded-xl border border-slate-200 bg-white px-4 py-2.5 pr-10 text-sm text-slate-900 shadow-sm outline-none transition focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 sm:w-80"
              />
              <button
                @click="search"
                class="pointer-events-none absolute right-3 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-600"
              >
                ⌕
              </button>
            </div>

            <Link
              :href="route('students.create')"
              class="inline-flex items-center justify-center rounded-xl bg-emerald-600 px-4 py-2.5 text-sm font-medium text-white shadow-sm transition hover:bg-emerald-700 focus:outline-none focus:ring-2 focus:ring-emerald-500 focus:ring-offset-2"
            >
              + Add Student
            </Link>
          </div>
        </div>

        <div v-if="page.props.flash?.success" class="mt-6 flex items-start gap-3 rounded-2xl border border-emerald-200 bg-emerald-50 px-4 py-3 text-emerald-900 shadow-sm">
          <span class="mt-0.5 inline-flex h-7 w-7 items-center justify-center rounded-full bg-emerald-600 text-white">
            ✓
          </span>
          <div class="text-sm font-medium">
            {{ page.props.flash.success }}
          </div>
        </div>

        <div class="mt-6 overflow-hidden rounded-3xl border border-slate-200 bg-white shadow-sm">

          <div class="flex flex-col gap-2 border-b border-slate-200 px-6 py-4 sm:flex-row sm:items-center sm:justify-between">
            <div>
              <div class="text-sm font-semibold text-slate-900">Students</div>
              <div class="mt-1 text-xs text-slate-500">
                Showing 
                <span class="font-medium text-slate-700">{{ from }}-{{ to }}</span>
                of 
                <span class="font-medium text-slate-700">{{ total }}</span>
              </div>
            </div>

            <div class="text-xs text-slate-500">
              Tip: keep student emails unique to avoid duplicates.
            </div>
          </div>

          <div class="overflow-x-auto">
            <table class="min-w-full">
              <thead class="bg-slate-50">
                <tr class="text-left">
                  <th class="px-6 py-3 text-xs font-semibold uppercase tracking-wide text-slate-600">Student No</th>
                  <th class="px-6 py-3 text-xs font-semibold uppercase tracking-wide text-slate-600">Student</th>
                  <th class="px-6 py-3 text-xs font-semibold uppercase tracking-wide text-slate-600">Email</th>
                  <th class="px-6 py-3 text-xs font-semibold uppercase tracking-wide text-slate-600">Actions</th>
                </tr>
              </thead>

              <tbody class="divide-y divide-slate-200 bg-white">
                <tr v-for="student in students" :key="student.id" class="transition hover:bg-slate-50">
                  <td class="whitespace-nowrap px-6 py-4 text-sm font-medium text-slate-900">{{ student.student_no }}</td>

                  <td class="px-6 py-4">
                    <div class="flex items-center gap-3">
                      <div class="inline-flex h-9 w-9 items-center justify-center rounded-xl bg-slate-100 text-slate-700">
                        {{ (student.first_name?.[0] ?? 'S') + (student.last_name?.[0] ?? '') }}
                      </div>
                      <div>
                        <div class="text-sm font-semibold text-slate-900">{{ student.first_name }} {{ student.last_name }}</div>
                        <div class="text-xs text-slate-500">ID: {{ student.id }}</div>
                      </div>
                    </div>
                  </td>

                  <td class="px-6 py-4 text-sm text-slate-700">
                    <span class="inline-flex items-center rounded-full bg-slate-100 px-2.5 py-1 text-xs font-medium text-slate-700">{{ student.email }}</span>
                  </td>

                  <td class="px-6 py-4 space-x-2">
                    <button @click="goToEdit(student)" class="text-blue-600 hover:underline">Edit</button>
                    <button @click="destroyStudent(student)" class="text-red-600 hover:underline">Delete</button>
                  </td>
                </tr>

                <tr v-if="students.length === 0">
                  <td colspan="4" class="px-6 py-14 text-center">
                    <div class="mx-auto max-w-sm">
                      <div class="text-base font-semibold text-slate-900">No results</div>
                      <div class="mt-1 text-sm text-slate-600">Try a different search, or add a new student.</div>
                      <div class="mt-4 flex items-center justify-center gap-2">
                        <button type="button" @click="q = ''" class="inline-flex items-center justify-center rounded-xl border border-slate-300 bg-white px-4 py-2 text-sm font-medium text-slate-700 shadow-sm transition hover:bg-slate-50">Clear search</button>
                        <Link :href="route('students.create')" class="inline-flex items-center justify-center rounded-xl bg-emerald-600 px-4 py-2 text-sm font-medium text-white shadow-sm transition hover:bg-emerald-700">+ Add Student</Link>
                      </div>
                    </div>
                  </td>
                </tr>

              </tbody>
            </table>
          </div>

          <!-- Pagination -->
          <div v-if="lastPage > 1" class="flex items-center justify-between border-t border-slate-200 px-6 py-4">
            <div class="text-sm text-slate-600">
              Page <span class="font-medium text-slate-900">{{ currentPage }}</span> of <span class="font-medium text-slate-900">{{ lastPage }}</span>
            </div>
            <div class="flex items-center gap-2">
              <button
                @click="goToPage(currentPage - 1)"
                :disabled="currentPage === 1"
                class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm font-medium text-slate-600 transition hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-50"
              >
                Previous
              </button>
              <button
                @click="goToPage(currentPage + 1)"
                :disabled="currentPage === lastPage"
                class="rounded-lg border border-slate-300 px-3 py-1.5 text-sm font-medium text-slate-600 transition hover:bg-slate-50 disabled:cursor-not-allowed disabled:opacity-50"
              >
                Next
              </button>
            </div>
          </div>

        </div>
      </div>
    </div>
  </AuthenticatedLayout>
</template>
