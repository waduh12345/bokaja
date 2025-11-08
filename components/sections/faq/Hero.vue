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
            <h3 class="text-center text-gray-100 text-3xl md:text-5xl font-semibold">
              Frequently Asked Questions (FAQ)
            </h3>
            
            <div class="flex-grow flex flex-col items-center md:items-stretch max-w-4xl mt-4">
          <div class="w-full relative">
            <input
              type="text"
              v-model="searchQuery"
              placeholder="Cari FAQ"
              class="w-full px-4 py-2.5  border-2 border-orange-500 rounded-sm focus:outline-none focus:ring-2 focus:ring-orange-300 text-sm"
            />
            <button
              type="submit"
              class="absolute right-0 top-0 h-full px-5 bg-[#0E2B4E] text-white rounded-r-sm hover:bg-orange-600 flex items-center"
              aria-label="Cari"
            >
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-5 h-5">
                <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z" />
              </svg>
            </button>
          </div>
        </div>  
            <p class="text-center text-white text-sm mt-1">
              Temukan jawaban cepat untuk pertanyaan umum.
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
