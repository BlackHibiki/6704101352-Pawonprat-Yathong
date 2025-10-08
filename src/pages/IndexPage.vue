<template>
  <q-page padding>
    <div class="q-pa-md" style="max-width: 400px">
      <q-form @submit="onSubmit" @reset="onReset" class="q-gutter-md">

        <q-input filled v-model="name" label="Your name" />
        <q-input filled v-model="age" label="Your age" type="number" />

        <div>
          <q-btn label="Submit" type="submit" color="primary" />
          <q-btn label="Reset" type="reset" color="secondary" flat class="q-ml-sm" />
        </div>

      </q-form>
    </div>
  </q-page>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const name = ref('')
const age = ref('')

function onSubmit () {
  alert(`Hello ${name.value}, age ${age.value}`)
}

function onReset () {
  name.value = ''
  age.value = ''
}
</script>
