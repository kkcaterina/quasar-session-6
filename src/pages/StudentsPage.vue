<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const students = [
  { id: 1, name: 'Алия Иванова', grade: 85 },
  { id: 2, name: 'Борис Петров', grade: 92 },
  { id: 3, name: 'Вера Сидорова', grade: 78 },
  { id: 4, name: 'Инга Игнатова', grade: 55 },
  { id: 5, name: 'Роберт Сычев', grade: 60 },
]

function goToStudent(id) {
  router.push({ name: 'student', params: { id } })
}
</script>

<template>
  <q-page class="q-pa-md">
    <h4 class="q-mt-none">Список студентов</h4>
    <q-table :rows="students" :columns="[
      { name: 'id', label: 'ID', field: 'id', align: 'left' },
      { name: 'name', label: 'Имя', field: 'name', align: 'left' },
      { name: 'grade', label: 'Оценка', field: 'grade', align: 'left' },
      { name: 'actions', label: 'Действия', align: 'right' },
    ]" row-key="id" flat bordered>
      <template v-slot:body-cell-actions="props">
        <q-td :props="props">
          <q-btn color="primary" label="Подробнее" icon="visibility" size="sm" @click="goToStudent(props.row.id)" />
        </q-td>
      </template>
    </q-table>
  </q-page>
</template>