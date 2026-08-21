<template>
  <q-page class="q-pa-md">
    <q-form class="q-gutter-md" style="max-width: 600px">
      <q-input
        filled
        v-model="name"
        label="Your name *"
        hint="Name and surname"
      />
      <q-input filled type="number" v-model="age" label="Your age *" />

      <!-- เพิ่ม v-model="accept" ตรงนี้ -->
      <q-toggle v-model="accept" label="I accept the license and terms" />

      <div>
        <q-btn label="SUBMIT" type="submit" color="primary" />
        <q-btn
          label="RESET"
          type="reset"
          color="primary"
          flat
          class="q-ml-sm"
        />
      </div>
    </q-form>
  </q-page>
</template>

<script setup lang="ts">
import { ref } from "vue";

const name = ref<string | null>(null);
const age = ref<number | null>(null);
const accept = ref<boolean>(false);
</script>
