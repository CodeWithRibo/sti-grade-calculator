<script setup>
import { ref } from 'vue'

const x = (name) => {
  alert('This name is ' + name)
}
</script>

<template>
  <div class="flex items-center justify-center flex-col">
    <button type="submit" class="px-5 py-2 border bg-blue-500" v-on:click="x('Cjay')">
      Testing Submit Data
    </button>
  </div>
</template>

<style scoped></style>
