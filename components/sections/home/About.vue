<template>
    <section class="py-12">
      <AtomsContainer>
        <div class="grid md:grid-cols-2 gap-10 xl:gap-14 relative">
          <div class="flex md:h-full">
            <div
              class="w-full md:h-full rounded-3xl shadow-lg shadow-box-shadow"
            >
              <img
                :src="home?.gambar"
                alt="JASAKODING.AI"
                class="w-full h-full object-cover rounded-2xl"
              />
            </div>
          </div>
          <div class="md:py-2 lg:py-2 relative">
            <div class="absolute right-0 top-0 h-full w-full flex justify-end">
              <span class="flex opacity-20">
                <span
                  class="w-16 h-32 rounded-l-full flex bg-primary blur-2xl"
                ></span>
                <span
                  class="w-16 h-32 rounded-r-full flex bg-[#f88fc2] blur-2xl mt-14"
                ></span>
              </span>
            </div>
            <div class="relative">
              <AtomsTitle :texte="setting?.title" id="about"/>
              <div class="pt-6 text-black-700 dark:text-black-300 text-xl md:text-xl text-left" v-html="setting?.about_us"></div>
              <AtomsTitle class="pt-8" texte="Visi"/>
              <p class="pt-4 text-black-700 dark:text-black-300 text-xl md:text-xl text-left">
                Menjadi perusahaan yang mempunyai pelayanan yang terpercaya, lengkap dan professional
              </p>
              <AtomsTitle class="pt-8" texte="Misi"/>
              <ul class="pt-4 text-black-700 dark:text-black-300 text-xl md:text-xl text-left list-disc pl-5">
               <li>Menjadi perusahaan yang terdepan pada bidangnya</li>
               <li>Menyalurkan awak kapal yang terlatih dan kompeten di bidangnya</li>
               <li>Memberikan pelayanan yang maksimal dan professional</li>
               <li>Memperluas lapangan kerja untuk kemakmuran pelaut Indonesia</li>
              </ul>
            </div>
          </div>
        </div>
      </AtomsContainer>
    </section>
  </template>
  
  
<script setup lang="ts">
  import { ref, onMounted } from "vue";
  import { getSetting, getHome } from "@/composables/utils";
  
  const setting = ref<any>(null);
  const home = ref<any>(null);
  
  onMounted(async () => {
    home.value = await getHome();
    setting.value = await getSetting();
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
