<script setup>
import { ref, computed } from "vue"
import { useRouter } from "vue-router"
import { students } from '../data/students'

const router = useRouter()

const search = ref("")

const filteredStudents = computed(() => {
  const query = search.value.trim().toLowerCase();
  if (!query) return students;
  return students.filter((s) => s.name.toLowerCase().includes(query));
})

const columns = [
  { name: "id", label: "ID", field: "id", align: "left" },
  { name: "name", label: "Имя", field: "name", align: "left" },
  { name: "actions", label: "Действия", align: "right" },
]

function goToStudent(id) {
  router.push({ name: "student", params: { id } })
}
</script>

<template>
  <q-page class="q-pa-md">
    <div class="row items-center justify-between q-mb-md">
      <h4 class="q-mt-none q-mb-none">Список студентов</h4>
      <q-input v-model="search" dense outlined debounce="200" placeholder="Поиск по имени..." style="min-width: 260px">
        <template v-slot:prepend>
          <q-icon name="search" />
        </template>
        <template v-slot:append v-if="search">
          <q-icon name="close" class="cursor-pointer" @click="search = ''" />
        </template>
      </q-input>
    </div>
    <q-table :rows="filteredStudents" :columns="columns" row-key="id" flat bordered
      :rows-per-page-options="[5, 10, 20]">
      <template v-slot:body-cell-actions="props">
        <q-td :props="props">
          <q-btn color="primary" label="Подробнее" icon="visibility" size="sm" @click="goToStudent(props.row.id)" />
        </q-td>
      </template>
      <template v-slot:no-data>
        <div class="full-width row justify-center q-pa-md text-grey">
          <q-icon name="search_off" size="sm" class="q-mr-sm" />
          Никого не нашли по запросу «{{ search }}»
        </div>
      </template>
    </q-table>
  </q-page>
</template>
