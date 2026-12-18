<script setup>
import { ref } from 'vue'
import { onMounted } from 'vue'
import { useStudentsStore } from '../stores/students'
import { useAuthStore } from '../stores/auth'
import { useRouter } from 'vue-router'

const leftDrawerOpen = ref(false)
const store = useStudentsStore()
const auth = useAuthStore()
const router = useRouter()

onMounted(() => store.loadStudents())

const links = [
  { label: 'Главная', icon: 'home', to: '/', exact: true },
  { label: 'Студенты', icon: 'people', to: '/students' },
  { label: 'О курсе', icon: 'info', to: '/about' },
]

function onLogout() {
  auth.logout()
  router.push({ name: 'login' })
}
</script>

<template>
  <q-layout view="hHh lpR fFf">
    <q-header elevated class="bg-primary text-white">
      <q-toolbar>
        <q-btn flat round icon="menu" @click="leftDrawerOpen = !leftDrawerOpen" />
        <q-toolbar-title>Управление студентами</q-toolbar-title>
        <q-btn
          v-if="auth.isAuthenticated"
          flat
          no-caps
          icon="person"
          :label="auth.user.name || auth.user.username"
          class="q-mr-sm"
        >
          <q-menu>
            <q-list style="min-width: 180px">
              <q-item>
                <q-item-section>
                  <q-item-label>{{ auth.user.name }}</q-item-label>
                  <q-item-label caption>{{ auth.user.username }}</q-item-label>
                </q-item-section>
              </q-item>
              <q-separator />
              <q-item clickable v-close-popup @click="onLogout">
                <q-item-section avatar><q-icon name="logout" /></q-item-section>
                <q-item-section>Выйти</q-item-section>
              </q-item>
            </q-list>
          </q-menu>
        </q-btn>
        <q-btn
          v-else
          flat
          no-caps
          icon="login"
          label="Войти"
          :to="{ name: 'login' }"
        />
      </q-toolbar>
    </q-header>
    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
      <q-list>
        <q-item
          v-for="link in links"
          :key="link.label"
          clickable
          v-ripple
          :to="link.to"
          :exact="link.exact"
          active-class="text-primary"
        >
          <q-item-section avatar><q-icon :name="link.icon" /></q-item-section>
          <q-item-section>{{ link.label }}</q-item-section>
        </q-item>
      </q-list>
    </q-drawer>
    <q-page-container>
      <q-banner v-if="store.error" class="bg-red-1 text-negative">
        {{ store.error }}
        <template #action>
          <q-btn flat label="Обновить данные" :disable="store.busy"
            @click="store.loadStudents()" />
        </template>
      </q-banner>
      <router-view />
    </q-page-container>
  </q-layout>
</template>