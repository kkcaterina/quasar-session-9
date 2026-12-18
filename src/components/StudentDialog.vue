<script setup>
import { reactive, watch } from 'vue'

const show = defineModel({ type: Boolean, default: false })

const props = defineProps({
  student: { type: Object, default: null },
  saving: { type: Boolean, default: false }
})

const emit = defineEmits(['save'])

const form = reactive({
  name: '',
  grade: '',
  group: '',
  enrollmentDate: '',
  status: 'active',
  expelledReason: '',
})

watch(
  () => props.student,
  (student) => {
    Object.assign(form, {
      name: student?.name ?? '',
      grade: student?.grade ?? '',
      group: student?.group ?? '',
      enrollmentDate: student?.enrollmentDate ?? '',
      status: student?.status ?? 'active',
      expelledReason: student?.expelledReason ?? '',
    })
  },
  { immediate: true }
)

const groupOptions = [
  { label: 'ИВТ-101', value: 'ИВТ-101' },
  { label: 'ИВТ-102', value: 'ИВТ-102' },
  { label: 'ПИ-201', value: 'ПИ-201' },
]

const nameRules = [
  (val) => (val && val.trim().length >= 2) || 'Минимум 2 символа'
]

const gradeRules = [
  (val) => (val !== '' && val !== null) || 'Введите оценку',
  (val) => (Number(val) >= 0 && Number(val) <= 100) || 'Оценка от 0 до 100'
]

const expelledReasonRules = [
  (val) => {
    if (form.status !== 'expelled') return true
    return (val && val.trim().length > 0) || 'Укажите причину отчисления'
  },
]

function onSubmit() {
  if (props.saving) return
  emit('save', {
    name: form.name.trim(),
    grade: Number(form.grade),
    group: form.group,
    enrollmentDate: form.enrollmentDate,
    status: form.status,
    expelledReason: form.expelledReason,
  })
}
</script>

<template>
  <q-dialog v-model="show" persistent>
    <q-card style="min-width: 340px">
      <q-card-section>
        <div class="text-h6">
          {{ student ? 'Редактирование' : 'Новый студент' }}
        </div>
      </q-card-section>
      <q-form @submit="onSubmit">
        <q-card-section class="q-gutter-md">
          <q-input v-model="form.name" label="Имя" outlined autofocus :rules="nameRules" />
          <q-input v-model="form.grade" label="Оценка (0-100)" type="number" outlined :rules="gradeRules" />
          <q-select v-model="form.group" :options="groupOptions" label="Группа *" emit-value map-options outlined
            :rules="[(val) => !!val || 'Выберите группу']" />
          <q-input v-model="form.enrollmentDate" label="Дата поступления *" outlined
            :rules="[(val) => !!val || 'Укажите дату']">
            <template #append>
              <q-icon name="event" class="cursor-pointer">
                <q-popup-proxy cover transition-show="scale" transition-hide="scale">
                  <q-date v-model="form.enrollmentDate" mask="YYYY-MM-DD">
                    <div class="row items-center justify-end">
                      <q-btn v-close-popup label="Закрыть" color="primary" flat />
                    </div>
                  </q-date>
                </q-popup-proxy>
              </q-icon>
            </template>
          </q-input>
          <q-option-group v-model="form.status" :options="[
            { label: 'Активен', value: 'active' },
            { label: 'Академический отпуск', value: 'leave' },
            { label: 'Отчислен', value: 'expelled' },
          ]" color="primary" inline />
          <q-input v-if="form.status === 'expelled'" v-model="form.expelledReason" label="Причина отчисления *" outlined
            :rules="expelledReasonRules" />
        </q-card-section>
        <q-card-actions align="right">
          <q-btn flat label="Отмена" v-close-popup :disable="saving" />
          <q-btn color="primary" label="Сохранить" type="submit" :loading="saving" :disable="saving" />
        </q-card-actions>
      </q-form>
    </q-card>
  </q-dialog>
</template>