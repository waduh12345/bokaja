<template>
  <section class="h-[300px] bg-[#0151CA] bg-cover bg-center">
    <AtomsContainer class="h-full">
      <div class="grid grid-cols-1 sm:grid-cols-1 md:grid-cols-1 gap-6 h-full">
        <div class="relative min-h-[180px] h-full flex items-center justify-center">
          <div class="absolute left-0 top-0 h-full w-full flex justify-end">
            <span class="flex opacity-20">
              <span class="w-16 h-32 rounded-l-full flex bg-primary blur-2xl"></span>
              <span class="w-16 h-32 rounded-r-full flex bg-[#f88fc2] blur-2xl mt-14"></span>
            </span>
          </div>
          <div class="relative mt-[125px] md:mt-[105px]">
            <h3 class="text-center text-gray-300 text-3xl md:text-5xl font-semibold">{{ pageTitle }} 🧑‍🎓</h3>
            <h3 class="text-center text-gray-300 text-xl md:text-2xl mt-2">Dari Impian ke Pelayaran, Wujudkan Karirmu di Lautan Bersama Kami</h3>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>
<script setup lang="ts">
import { computed } from 'vue';
import { useRoute } from 'vue-router'; // Di Nuxt 3, ini seringkali auto-imported

const route = useRoute();

// 'slug' di sini HARUS SAMA dengan nama di dalam kurung siku pada nama file Anda ([slug].vue)
const parameterValue = computed(() => route.name as string);

const pageTitle = computed(() => {
  const val = parameterValue.value;
  if (val) {
    return val.charAt(0).toUpperCase() + val.slice(1).toUpperCase(); // Membuat huruf pertama kapital, misal "Tim"
  }
  return 'Profil'; // Fallback
});
</script>

<style scoped>
/* Gaya CSS spesifik komponen Anda bisa ditambahkan di sini jika perlu */
/* Pastikan kelas 'bg-primary' terdefinisi di konfigurasi Tailwind CSS Anda */
</style>