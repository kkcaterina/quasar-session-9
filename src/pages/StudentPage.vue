<script setup>
import { computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useStudentsStore } from '../stores/students'
import { PASS_GRADE } from '../constants'

const route = useRoute()
const store = useStudentsStore()

const studentId = computed(() => Number(route.params.id))
const student = computed(() =>
  store.students.find(s => s.id === studentId.value) || null)

onMounted(() => {
  if (!store.loaded && !store.loading) {
    store.loadStudents()
  }
})

function enrollmentLabel(status) {
  return {
    active: 'Активен',
    leave: 'Академический отпуск',
    expelled: 'Отчислен',
  }[status] || '—'
}

function enrollmentColor(status) {
  return {
    active: 'positive',
    leave: 'warning',
    expelled: 'negative',
  }[status] || 'grey'
}
</script>

<template>
  <q-page padding>
    <q-btn
      flat
      icon="arrow_back"
      label="Назад к списку"
      :to="{ name: 'students' }"
      class="q-mb-md"
    />

    <q-spinner v-if="store.loading || !store.loaded" color="primary" size="40px" />

    <q-card v-else-if="student" flat bordered>
      <q-card-section>
        <div class="text-h5">{{ student.name }}</div>
        <p>ID: {{ student.id }}</p>
        <p>Оценка: {{ student.grade }}</p>
        <q-badge :color="student.grade >= PASS_GRADE ? 'positive' : 'negative'">
          {{ student.grade >= PASS_GRADE ? 'Сдал' : 'Не сдал' }}
        </q-badge>
        <div class="text-subtitle1">Группа: {{ student.group }}</div>
        <div class="text-subtitle1">Дата поступления: {{ student.enrollmentDate }}</div>
        <q-badge :color="enrollmentColor(student.status)">
          {{ enrollmentLabel(student.status) }}
        </q-badge>
        <div v-if="student.status === 'expelled'" class="text-caption text-negative">
          Причина отчисления: {{ student.expelledReason }}
        </div>
        <div v-if="student.status === 'leave'" class="text-caption text-negative">
          Дата окончания отпуска: {{ student.leaveEndDate }}
        </div>
      </q-card-section>
    </q-card>
    <q-banner v-else class="bg-negative text-white">
      Студент с ID {{ route.params.id }} не найден.
    </q-banner>
  </q-page>
</template>