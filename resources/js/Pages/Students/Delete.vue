<template>
  <button @click="destroy" :disabled="form.processing">
    {{ form.processing ? 'Deleting...' : 'Delete' }}
  </button>
</template>

<script setup>
import { useForm } from '@inertiajs/inertia-vue3'
const props = defineProps({ student: Object })
const form = useForm()
function destroy() {
  if (!props.student || !props.student.id) return
  if (!confirm('Delete this student?')) return
  form.delete(`/students/${props.student.id}`)
}
</script>