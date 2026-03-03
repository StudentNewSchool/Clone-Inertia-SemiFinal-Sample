<template>
  <AuthenticatedLayout>
    <div class="max-w-3xl mx-auto p-6 bg-white shadow-md rounded-md mt-10">
      <h1 class="text-2xl font-semibold mb-6">
        Edit Student
      </h1>

      <form @submit.prevent="submit" class="space-y-4">

        <div>
          <label>Student No</label>
          <input v-model="form.student_no" class="w-full border px-3 py-2 rounded" />
        </div>

        <div>
          <label>First Name</label>
          <input v-model="form.first_name" class="w-full border px-3 py-2 rounded" />
        </div>

        <div>
          <label>Last Name</label>
          <input v-model="form.last_name" class="w-full border px-3 py-2 rounded" />
        </div>

        <div>
          <label>Email</label>
          <input v-model="form.email" type="email" class="w-full border px-3 py-2 rounded" />
        </div>

        <div class="flex space-x-4">
          <button type="submit" class="bg-blue-600 text-white px-4 py-2 rounded">
            Save
          </button>

          <Link
            :href="route('students.index')"
            class="bg-gray-300 px-4 py-2 rounded"
          >
            Cancel
          </Link>
        </div>

      </form>
    </div>
  </AuthenticatedLayout>
</template>

<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'
import { useForm, Link } from '@inertiajs/vue3'

const props = defineProps({
  student: Object
})

const form = useForm({
  student_no: props.student.student_no,
  first_name: props.student.first_name,
  last_name: props.student.last_name,
  email: props.student.email,
})

function submit() {
  form.put(route('students.update', props.student.id))
}
</script>