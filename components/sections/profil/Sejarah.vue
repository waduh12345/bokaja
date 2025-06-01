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
                <AtomsTitle texte="Kisah Kami: Membangun Jembatan Menuju Sukses di Lautan"/>
              </div>
              <p class="pt-4 text-black-700 dark:text-black-300 text-lg md:text-lg"> Setiap perjalanan dimulai dengan sebuah visi. Telusuri kisah di balik layar PT. Globalindo Jakarta—bagaimana kami berawal, tantangan yang telah kami lalui, dan pencapaian yang menjadikan kami seperti sekarang. Kami bangga menjadi bagian dari ribuan kisah sukses para pelaut Indonesia yang telah meraih mimpi berkarir di kancah internasional melalui dedikasi dan layanan kami.</p>
              <p class="pt-4 text-black-700 dark:text-black-300 text-lg md:text-lg"> Sejak didirikan pada 2003, PT. Globalindo Jakarta terus bertumbuh dan beradaptasi untuk menjadi salah satu agen rekrutmen kapal pesiar terdepan di Indonesia. Halaman ini menceritakan evolusi kami, bagaimana kami membangun kepercayaan dengan para kandidat dan mitra perusahaan, serta komitmen kami yang tak tergoyahkan untuk integritas, profesionalisme, dan kesuksesan bersama.</p>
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