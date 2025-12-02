<script setup>
import { ref } from 'vue'
import { CalculatorIcon } from '@heroicons/vue/24/outline'
import { ArrowPathIcon } from '@heroicons/vue/24/outline'
import { ExclamationCircleIcon } from '@heroicons/vue/24/outline'
import GradingTable from '@/components/GradingTable.vue'

const prelims = ref('')
const midterms = ref('')
const preFinals = ref('')
const finals = ref('')

let gwa = ref('')
let numericalGrade = ref('')
let status = ref('')

const calculateGrade = () => {
  gwa.value =
    parseFloat(prelims.value) * 0.2 +
    parseFloat(midterms.value) * 0.2 +
    parseFloat(preFinals.value) * 0.2 +
    parseFloat(finals.value) * 0.4

  switch (true) {
    case gwa.value >= 97.5 && gwa.value <= 100.0:
      numericalGrade = '1.00'
      status = 'Excellent'
      break
    case gwa.value >= 94.5 && gwa.value <= 97.49:
      numericalGrade = '1.25'
      status = 'Very Good'
      break
    case gwa.value >= 91.5 && gwa.value <= 94.49:
      numericalGrade = '1.50'
      status = 'Very Good'
      break
    case gwa.value >= 86.5 && gwa.value <= 91.49:
      numericalGrade = '1.75'
      status = 'Very Good'
      break
    case gwa.value >= 81.5 && gwa.value <= 86.49:
      numericalGrade = '2.00'
      status = 'Satisfactory'
      break
    case gwa.value >= 76.0 && gwa.value <= 91.49:
      numericalGrade = '2.25'
      status = 'Satisfactory'
      break
    case gwa.value >= 70.5 && gwa.value <= 75.99:
      numericalGrade = '2.50'
      status = 'Satisfactory'
      break
    case gwa.value >= 65.0 && gwa.value <= 70.49:
      numericalGrade = '2.75'
      status = 'Fair'
      break
    case gwa.value >= 59.5 && gwa.value <= 64.49:
      numericalGrade = '3.00'
      status = 'Fair'
      break
    case gwa.value <= 59.49:
      numericalGrade = '5.00'
      status = 'Failed'
      break
  }
}

const resetVal = () => {
  gwa.value = ''
  numericalGrade = ''
  status = ''
  prelims.value = ''
  midterms.value = ''
  preFinals.value = ''
  finals.value = ''
}
</script>

<template>
  <section class="pt-14 mx-auto max-w-3xl min-h-screen">
    <fieldset class="border border-gray-200 rounded-lg p-5 shadow">
      <div class=" space-y-3 md:space-y-0 md:flex justify-between">
        <div>
          <h2 class="text-gray-900 font-semibold text-xl">Enter your Grades</h2>
          <p class="text-gray-500 text-sm">
            Input your grades for each term to calculate your final GWA
          </p>
        </div>
        <div
          onclick="my_modal_1.showModal()"
          class="text-[#004AAD] cursor-default text-sm flex items-center gap-1"
        >
          <ExclamationCircleIcon class="size-4 text-[#004AAD]" />
          View Grading Table
        </div>
      </div>

      <GradingTable />
      <div class="grid md:grid-cols-2 gap-x-5">
        <div class="my-3 flex flex-col space-y-2">
          <label for="prelim" class="font-semibold">Prelim Grade</label>
          <input
            type="number"
            class="border border-gray-200 rounded-lg p-2"
            v-model="prelims"
            placeholder="Enter grade"
            required
          />
        </div>
        <div class="my-3 flex flex-col space-y-2">
          <label for="midterm" class="font-semibold">Midterm Grade</label>
          <input
            type="number"
            class="border border-gray-200 rounded-lg p-2"
            v-model="midterms"
            placeholder="Enter grade"
            required
          />
        </div>
        <div class="my-3 flex flex-col space-y-2">
          <label for="pre-final-grade" class="font-semibold">Pre-Final Grade</label>
          <input
            type="number"
            class="border border-gray-200 rounded-lg p-2"
            v-model="preFinals"
            placeholder="Enter grade"
            required
          />
        </div>
        <div class="my-3 flex flex-col space-y-2">
          <label for="final-grade" class="font-semibold">Final Grade</label>
          <input
            type="number"
            class="border border-gray-200 rounded-lg p-2"
            v-model="finals"
            placeholder="Enter grade"
          />
        </div>
      </div>
      <div class="md:flex gap-5 space-y-5 mt-5 md:space-y-0">
        <button
          @click="calculateGrade"
          class="flex gap-2 items-center justify-center bg-[#FFD200] hover:opacity-75 py-2 w-full cursor-pointer text-[#004AAD] rounded-md shadow transition-all duration-300"
        >
          <CalculatorIcon class="size-6 text-[#004AAD]" />
          Calculate Grade
        </button>
        <div>
          <button
            @click="resetVal"
            class="border border-[#004AAD] text-[#004AAD] flex gap-2 items-center justify-center py-2 w-full md:px-4 rounded-lg shadow hover:bg-[#004AAD] hover:text-white cursor-pointer transition-all duration-300"
          >
            <ArrowPathIcon class="size-5 text-[#004AAD] hover:text-white" />
            Reset
          </button>
        </div>
      </div>
    </fieldset>
    <div v-if="gwa" class="mt-10 border border-gray-200 rounded-lg p-5 shadow">
      <h1 class="text-xl font-semibold mb-3">Your Results</h1>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
        <div class="border border-gray-200 rounded-lg bg-gray-100 p-5 text-center">
          <h2 class="text-gray-500">Final GWA</h2>
          <span class="text-[#0033cc]">{{ gwa.toFixed(2) || 0 }}% </span>
        </div>
        <div class="border border-gray-200 rounded-lg bg-gray-100 p-5 text-center">
          <h2 class="text-gray-500">Numerical Grade</h2>
          <span class="text-[#0033cc]">{{ numericalGrade || 0 }} </span>
        </div>
        <div
          v-if="gwa >= 59.5 && gwa <= 100.0"
          class="border border-green-100 rounded-lg bg-green-50 p-5 text-center"
        >
          <h2 class="text-gray-500">Status</h2>
          <span class="text-green-600 font-semibold">{{ status || 'Failed' }} </span>
        </div>
        <div v-else class="border rounded-lg bg-red-50 border-red-100 p-5 text-center">
          <h2 class="text-gray-500">Status</h2>
          <span class="text-red-600 font-semibold">{{ status || 'Failed' }} </span>
        </div>
      </div>
    </div>
  </section>
</template>
