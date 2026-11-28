<script setup>
import { computed, onUnmounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { students } from '../data/students'

const PASS_THRESHOLD = 60

const route = useRoute()
const router = useRouter()

const studentId = computed(() => Number(route.params.id))

const currentIndex = computed(() =>
  students.findIndex((s) => s.id === studentId.value)
)

const student = computed(() =>
  currentIndex.value === -1 ? null : students[currentIndex.value]
)

const isPassed = computed(() => student.value !== null && student.value.grade >= PASS_THRESHOLD)
const statusLabel = computed(() => (isPassed.value ? 'Сдал' : 'Не сдал'))
const statusColor = computed(() => (isPassed.value ? 'positive' : 'negative'))
const prevStudent = computed(() =>
  currentIndex.value > 0 ? students[currentIndex.value - 1] : null
)
const nextStudent = computed(() =>
  currentIndex.value !== -1 && currentIndex.value < students.length - 1
    ? students[currentIndex.value + 1]
    : null
)

function goToStudent(s) {
  if (s) router.push({ name: 'student', params: { id: s.id } })
}

function goBackToList() {
  router.push('/students')
}

let redirectTimer = null

if (student.value === null) {
  redirectTimer = setTimeout(() => {
    router.push('/students')
  }, 3000)
}

onUnmounted(() => {
  if (redirectTimer) clearTimeout(redirectTimer)
})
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
        <q-chip outline color="grey" icon="tag">
          ID: {{ student.id }}
        </q-chip>
      </div>
      <q-linear-progress
        :value="student.grade / 100"
        :color="statusColor"
        size="12px"
        class="q-mt-md"
      />
      <div class="text-caption q-mt-xs">
        Порог сдачи: {{ PASS_THRESHOLD }} баллов
      </div>
      <div class="row q-gutter-sm q-mt-lg">
        <q-btn
          outline
          color="primary"
          icon="chevron_left"
          label="Предыдущий"
          :disable="!prevStudent"
          @click="goToStudent(prevStudent)"
        >
          <q-tooltip v-if="!prevStudent">Это первый студент в списке</q-tooltip>
        </q-btn>
        <q-btn
          outline
          color="primary"
          icon-right="chevron_right"
          label="Следующий"
          :disable="!nextStudent"
          @click="goToStudent(nextStudent)"
        >
          <q-tooltip v-if="!nextStudent">Это последний студент в списке</q-tooltip>
        </q-btn>
      </div>
      <div class="text-caption q-mt-sm text-grey" v-if="prevStudent || nextStudent">
        <span v-if="prevStudent">← {{ prevStudent.name }}</span>
        <span v-if="prevStudent && nextStudent"> &nbsp;|&nbsp; </span>
        <span v-if="nextStudent">{{ nextStudent.name }} →</span>
      </div>
    </div>
    <div v-else>
      <q-banner class="bg-negative text-white" rounded>
        <template v-slot:avatar>
          <q-icon name="error" />
        </template>
        Студент с ID <strong>{{ studentId }}</strong> не найден.
        <div class="text-caption q-mt-xs">
          Через 3 секунды вы будете перенаправлены к списку студентов...
        </div>
      </q-banner>
    </div>
  </q-page>
</template>