<script setup>
import { ref } from 'vue'

const leftDrawerOpen = ref(false)

const links = [
  { label: 'Главная', icon: 'home', to: '/', exact: true },
  { label: 'Студенты', icon: 'school', to: '/students' },
  { label: 'О проекте', icon: 'info', to: '/about' },
]
</script>

<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-btn flat round icon="menu" @click="leftDrawerOpen = !leftDrawerOpen" />
        <q-toolbar-title>Управление студентами</q-toolbar-title>
      </q-toolbar>
    </q-header>
    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item v-for="link in links" :key="link.label" clickable v-ripple :to="link.to" :exact="link.exact"
          active-class="text-primary">
          <q-item-section avatar>
            <q-icon :name="link.icon" />
          </q-item-section>
          <q-item-section>{{ link.label }}</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>
    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>
