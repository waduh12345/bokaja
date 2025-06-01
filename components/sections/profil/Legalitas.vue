<template>
    <section class="pt-4 md:pt-14 py-20">
      <AtomsContainer>
        <div class="grid md:grid-cols-2 gap-10 xl:gap-14 relative">
          <div class="flex md:h-full">
            <div class="w-full md:h-full rounded-3xl border border-box-border">
                <NuxtImg :src="home?.gambar" alt="JASAKODING.AI" class="w-full h-full object-cover rounded-2xl" />
            </div>
          </div>
          <div class="md:py-2 lg:py-4 relative">
            <div class="absolute right-0 top-0 h-full w-full flex justify-end">
              <span class="flex opacity-20">
                <span class="w-16 h-32 rounded-l-full flex bg-primary blur-2xl"></span>
                <span class="w-16 h-32 rounded-r-full flex bg-[#f88fc2] blur-2xl mt-14"></span>
              </span>
            </div>
            <div class="relative">
              <div class="flex items-center gap-4">
                <AtomsTitle texte="Legalitas dan Kepatuhan Hukum PT. Globalindo Jakarta"/>
              </div>
              <p class="pt-4 text-black-700 dark:text-black-300 text-sm md:text-base">
                Di PT. Globalindo Jakarta, kami menempatkan integritas, legalitas, dan kepatuhan terhadap semua peraturan perundang-undangan sebagai pilar utama dalam setiap aspek operasional kami. Kami memahami sepenuhnya bahwa kepercayaan Anda sebagai calon kru maupun mitra perusahaan kapal pesiar dibangun atas dasar transparansi dan jaminan bahwa kami beroperasi secara sah dan bertanggung jawab. Komitmen kami adalah untuk memastikan bahwa setiap langkah dalam proses perekrutan dijalankan sesuai dengan hukum yang berlaku di Indonesia serta standar etika internasional dalam industri maritim.
              </p>
              <p class="pt-4 text-black-700 dark:text-black-300 text-sm md:text-base">
                Sebagai wujud nyata dari komitmen tersebut, PT. Globalindo Jakarta adalah sebuah badan usaha yang terdaftar secara resmi dan telah memiliki seluruh perizinan yang diperlukan dari instansi pemerintah yang berwenang di Republik Indonesia untuk menyelenggarakan kegiatan sebagai agen perekrutan dan penempatan awak kapal pesiar. Ini termasuk (namun tidak terbatas pada) registrasi perusahaan yang sah, lisensi operasional sebagai penyalur tenaga kerja, serta kepatuhan terhadap regulasi ketenagakerjaan dan perlindungan pekerja migran Indonesia, sehingga setiap proses rekrutmen yang kami lakukan memiliki landasan hukum yang kuat.
              </p>
              <p class="pt-4 text-black-700 dark:text-black-300 text-sm md:text-base">
                Kami percaya bahwa dengan beroperasi di bawah kerangka hukum yang jelas, kami tidak hanya melindungi perusahaan kami, tetapi yang lebih penting adalah memberikan perlindungan dan kepastian bagi Anda. Memilih PT. Globalindo Jakarta berarti Anda memilih mitra yang mengutamakan keamanan, akuntabilitas, dan penghormatan terhadap hak-hak Anda sebagai profesional maritim. Kami berkomitmen untuk terus menjaga standar kepatuhan tertinggi demi kelancaran dan kesuksesan karir Anda di lautan.
              </p>
            </div>
          </div>
        </div>
      </AtomsContainer>
    </section>
  </template>
    <script setup lang="ts">
    import {
      useRoute,
      useRouter
    } from 'vue-router';
    import {
      ref,
      onMounted
    } from 'vue';
    import { getHome } from "@/composables/utils";
    
    const home = ref<any>(null);
    onMounted(async () => {
        home.value = await getHome();
    });
  </script>
  <style>
    @keyframes fade-in {
      from {
        opacity: 0;
        transform: translateY(20px);
      }
  
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
  
    .animate-fade-in {
      animation: fade-in 1s ease-out forwards;
    }
  </style>
  <style scoped>
    .pricing-table th,
    .pricing-table td {
      @apply border p-3 text-sm text-left;
    }
  
    .pricing-table thead tr {
      background-color: #9f91e1;
      color: white;
    }
  </style>