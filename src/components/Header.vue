<script setup>
import { AcademicCapIcon } from '@heroicons/vue/24/outline'
</script>

<template>
  <header class="bg-[#004AAD] text-white py-8 px-4">
    <nav class="mx-auto max-w-md flex items-center flex-col space-y-3">
      <div class="flex items-center gap-3">
        <AcademicCapIcon class="size-8 text-white" />
        <h1 class="text-xl sm:text-2xl">STI College Grading Calculator</h1>
      </div>
      <div class="border-2 w-20 border-[#FFD200] "></div>
      <p class="text-sm">Input your academic results to compute final grade</p>
    </nav>
  </header>
</template>
