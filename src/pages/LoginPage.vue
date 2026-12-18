<script setup>
import { ref, computed, onBeforeUnmount } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useAuthStore } from '../stores/auth'

const username = ref('')
const password = ref('')
const errorMessage = ref('')
const loading = ref(false)

const failedAttempts = ref(0)
const lockUntil = ref(0)
const now = ref(Date.now())
let tick = null

const locked = computed(() => now.value < lockUntil.value)
const lockSecondsLeft = computed(() =>
  Math.max(0, Math.ceil((lockUntil.value - now.value) / 1000))
)

function startLock(seconds = 10) {
  lockUntil.value = Date.now() + seconds * 1000
  now.value = Date.now()
  if (tick) clearInterval(tick)
  tick = setInterval(() => {
    now.value = Date.now()
    if (now.value >= lockUntil.value) {
      clearInterval(tick)
      tick = null
      failedAttempts.value = 0
    }
  }, 250)
}

onBeforeUnmount(() => { if (tick) clearInterval(tick) })

const auth = useAuthStore()
const router = useRouter()
const route = useRoute()

async function onSubmit() {
  if (locked.value || loading.value) return
  errorMessage.value = ''
  loading.value = true
  try {
    await auth.login(username.value, password.value)
    failedAttempts.value = 0
    router.push(route.query.redirect || '/students')
  } catch (err) {
    failedAttempts.value += 1
    if (failedAttempts.value >= 3) {
      startLock(10)
      errorMessage.value = 'Слишком много попыток. Попробуйте через 10 секунд.'
    } else {
      errorMessage.value = err.message
    }
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <q-page class="flex flex-center">
    <q-card style="width: 340px">
      <q-card-section>
        <div class="text-h6">Вход в систему</div>
      </q-card-section>
      <q-form @submit="onSubmit" class="q-gutter-md q-pa-md">
        <q-input
          v-model="username"
          label="Логин"
          :rules="[(v) => !!v || 'Введите логин']"
          :disable="locked"
        />
        <q-input
          v-model="password"
          label="Пароль"
          type="password"
          :rules="[(v) => !!v || 'Введите пароль']"
          :disable="locked"
        />
        <div v-if="errorMessage" class="text-negative">{{ errorMessage }}</div>
        <q-btn
          :label="locked ? `Подождите ${lockSecondsLeft} с` : 'Войти'"
          type="submit"
          color="primary"
          class="full-width"
          :loading="loading"
          :disable="locked || loading"
        />
      </q-form>
    </q-card>
  </q-page>
</template>