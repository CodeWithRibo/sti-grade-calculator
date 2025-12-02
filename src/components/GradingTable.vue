<script setup>
</script>

<template>
  <dialog id="my_modal_1" class="modal">
    <div class="modal-box w-11/12 max-w-5xl">
      <h3 class="text-lg font-bold">Grading Scale Reference</h3>
      <p class="py-4">Reference guide for STI College grading equivalence and descriptions</p>
      <div class="overflow-x-auto rounded-box border border-base-content/5 bg-base-100">
        <table class="table">
          <thead>
          <tr>
            <th>Numerical Grade</th>
            <th>Percentage Equivalent</th>
            <th>Description</th>
          </tr>
          </thead>
          <tbody>
          <!-- row 1 -->
          <tr>
            <td>1.00</td>
            <td>97.50 – 100.00</td>
            <td>Excellent</td>
          </tr>
          <!-- row 2 -->
          <tr>
            <td>1.25</td>
            <td>94.50 – 97.49</td>
            <td>Very Good</td>
          </tr>
          <tr>
            <td>1.50</td>
            <td>91.50 – 94.49</td>
            <td>Very Good</td>
          </tr>
          <tr>
            <td>1.75</td>
            <td>86.50 – 91.49</td>
            <td>Very Good</td>
          </tr>
          <tr>
            <td>2.00</td>
            <td>81.50 – 86.49</td>
            <td>Satisfactory</td>
          </tr>
          <tr>
            <td>2.25</td>
            <td>76.00 – 81.49</td>
            <td>Satisfactory</td>
          </tr>
          <tr>
            <td>2.50</td>
            <td>70.50 – 75.99</td>
            <td>Satisfactory</td>
          </tr>
          <tr>
            <td>2.75</td>
            <td>65.00 – 70.49</td>
            <td>Fair</td>
          </tr>
          <tr>
            <td>3.00</td>
            <td>59.50 – 64.99</td>
            <td>Fair</td>
          </tr>
          <tr>
            <td>5.00</td>
            <td>0.00 – 59.49</td>
            <td>Failed</td>
          </tr>

          </tbody>
        </table>
      </div>

      <div class="modal-action">
        <form method="dialog">
          <button class="btn">Close</button>
        </form>
      </div>
    </div>
  </dialog>
</template>

<style scoped></style>
