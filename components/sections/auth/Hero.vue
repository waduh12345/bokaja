<script setup lang="ts">
import { ref } from 'vue';

// State untuk input pencarian FAQ
const searchQueryFaq = ref('');

// Fungsi placeholder jika ingin menambahkan logika pencarian nanti
const handleFaqSearch = () => {
  if (searchQueryFaq.value.trim()) {
    console.log('Mencari FAQ untuk:', searchQueryFaq.value);
    // Implementasikan logika pencarian di sini
    // Misalnya, emit event atau filter daftar FAQ yang ada
  }
};
</script>

<template>
  <section class="h-[300px] bg-[#0E2B4E] text-white bg-cover bg-center">
    <AtomsContainer class="h-full">
      <div class="grid grid-cols-1 sm:grid-cols-1 md:grid-cols-1 gap-6 h-full">
        <div class="relative min-h-[180px] h-full flex items-center justify-center">
          <div class="absolute left-0 top-0 h-full w-full flex justify-end pointer-events-none">
            <span class="flex opacity-20">
              <span class="w-16 h-32 rounded-l-full flex bg-primary blur-2xl"></span>
              <span class="w-16 h-32 rounded-r-full flex bg-[#f88fc2] blur-2xl mt-14"></span>
            </span>
          </div>

          <div class="relative mt-[100px] md:mt-[120px] w-full max-w-4xl text-center">
            <h3 class="text-center text-gray-100 text-2xl md:text-4xl font-semibold">
              Satu Langkah Lagi Menuju Penginapan Impian Anda
            </h3>
            
            <p class="text-center text-white hidden md:block md:text-lg mt-1">
              Ribuan villa, apartemen, dan rumah unik menanti. Temukan dan pesan properti favorit Anda dengan lebih cepat.
            </p>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>

<style scoped>
input[type="text"] {
  line-height: normal;
}
button[type="submit"] {
  margin-top: 0px;
  margin-right: 0px;
}
</style>
