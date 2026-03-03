<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'
import { computed, ref } from 'vue'
import { usePage, Link, router } from '@inertiajs/vue3'

const page = usePage()
const q = ref('')

const students = computed(() => page.props.students ?? [])

const filteredStudents = computed(() => {
  const query = q.value.trim().toLowerCase()
  if (!query) return students.value

  return students.value.filter((s) => {
    const fullName = `${s.first_name} ${s.last_name}`.toLowerCase()
    return (
      String(s.student_no).toLowerCase().includes(query) ||
      fullName.includes(query) ||
      String(s.email).toLowerCase().includes(query)
    )
  })
})

/* =========================
   CONFIRM EDIT
========================= */
const confirmEdit = (student) => {
  if (!confirm(`Are you sure you want to edit ${student.first_name} ${student.last_name}?`)) return

  router.visit(route('students.edit', student.id), {
    preserveScroll: true,
  })
}

/* =========================
   CONFIRM DELETE
========================= */
const destroyStudent = (student) => {
  if (!confirm(`Are you sure you want to delete ${student.first_name} ${student.last_name}?`)) return

  router.delete(route('students.destroy', student.id), {
    preserveScroll: true,
  })
}
</script>

<template>
  <AuthenticatedLayout>
    <div class="min-h-screen bg-gradient-to-b from-slate-50 to-white">
      <div class="mx-auto max-w-6xl px-4 py-10 sm:px-6 lg:px-8">

        <!-- Header -->
        <div class="flex flex-col gap-4 sm:flex-row sm:items-end sm:justify-between">
          <div>
            <h1 class="text-2xl font-semibold tracking-tight text-slate-900">
              Student Records
            </h1>
            <p class="mt-2 text-sm text-slate-600">
              Manage your students list and keep records up to date.
            </p>
          </div>

          <div class="flex flex-col gap-3 sm:flex-row sm:items-center">
            <input
              v-model="q"
              type="text"
              placeholder="Search..."
              class="rounded-xl border border-slate-200 px-4 py-2 text-sm sm:w-80"
            />

            <Link
              :href="route('students.create')"
              class="rounded-xl bg-emerald-600 px-4 py-2 text-sm font-medium text-white hover:bg-emerald-700"
            >
              + Add Student
            </Link>
          </div>
        </div>

        <!-- Success Message -->
        <div
          v-if="page.props.flash?.success"
          class="mt-6 rounded-xl bg-emerald-100 px-4 py-3 text-emerald-800"
        >
          {{ page.props.flash.success }}
        </div>

        <!-- Table -->
        <div class="mt-6 overflow-hidden rounded-3xl border bg-white shadow-sm">
          <div class="overflow-x-auto">
            <table class="min-w-full">
              <thead class="bg-slate-50">
                <tr class="text-left text-sm text-slate-600">
                  <th class="px-6 py-3">Student No</th>
                  <th class="px-6 py-3">Student</th>
                  <th class="px-6 py-3">Email</th>
                  <th class="px-6 py-3">Actions</th>
                </tr>
              </thead>

              <tbody class="divide-y">
                <tr
                  v-for="student in filteredStudents"
                  :key="student.id"
                  class="hover:bg-slate-50"
                >
                  <td class="px-6 py-4 text-sm">
                    {{ student.student_no }}
                  </td>

                  <td class="px-6 py-4 text-sm">
                    {{ student.first_name }} {{ student.last_name }}
                  </td>

                  <td class="px-6 py-4 text-sm">
                    {{ student.email }}
                  </td>

                  <td class="px-6 py-4 space-x-4">
                    
                    <!-- EDIT WITH CONFIRM -->
                    <button
                      @click="confirmEdit(student)"
                      class="text-blue-600 hover:underline"
                    >
                      Edit
                    </button>

                    <!-- DELETE WITH CONFIRM -->
                    <button
                      @click="destroyStudent(student)"
                      class="text-red-600 hover:underline"
                    >
                      Delete
                    </button>

                  </td>
                </tr>

                <tr v-if="filteredStudents.length === 0">
                  <td colspan="4" class="px-6 py-8 text-center text-slate-500">
                    No students found.
                  </td>
                </tr>

              </tbody>
            </table>
          </div>
        </div>

      </div>
    </div>
  </AuthenticatedLayout>
</template>