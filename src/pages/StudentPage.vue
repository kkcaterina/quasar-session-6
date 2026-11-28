<script setup>
import { useRoute, useRouter } from 'vue-router'
import { computed } from 'vue'

const route = useRoute()
const router = useRouter()

const students = [
  { id: 1, name: 'Алия Иванова', grade: 85 },
  { id: 2, name: 'Борис Петров', grade: 92 },
  { id: 3, name: 'Вера Сидорова', grade: 78 },
  { id: 4, name: 'Инга Игнатова', grade: 55 },
  { id: 5, name: 'Роберт Сычев', grade: 60 },
]

const PASS_THRESHOLD = 60

const studentId = computed(() => Number(route.params.id))

const student = computed(
  () => students.find((s) => s.id === studentId.value) || null
)

const isPassed = computed(() => student.value !== null && student.value.grade >= PASS_THRESHOLD)
const statusLabel = computed(() => (isPassed.value ? 'Сдал' : 'Не сдал'))
const statusColor = computed(() => (isPassed.value ? 'positive' : 'negative'))

function goBackToList() {
  router.push('/students')
}
</script>

<template>
  <q-page class="q-pa-md">
    <q-btn
      flat
      icon="arrow_back"
      label="Назад к списку"
      class="q-mb-md"
      @click="goBackToList"
    />
    <div v-if="student">
      <h4 class="q-mt-none">{{ student.name }}</h4>
      <div class="q-gutter-sm q-mb-md">
        <q-chip color="primary" text-color="white" icon="grade">
          Оценка: {{ student.grade }}
        </q-chip>
        <q-chip :color="statusColor" text-color="white" icon="check_circle">
          {{ statusLabel }}
        </q-chip>
      </div>
      <q-linear-progress
        :value="student.grade / 100"
        :color="statusColor"
        size="12px"
        class="q-mt-md"
      />
      <div class="text-caption q-mt-xs">Порог сдачи: {{ PASS_THRESHOLD }} баллов</div>
    </div>
    <div v-else>
      <q-banner class="bg-negative text-white" rounded>
        <template v-slot:avatar>
          <q-icon name="error" />
        </template>
        Студент с ID {{ studentId }} не найден.
      </q-banner>
    </div>
  </q-page>
</template>