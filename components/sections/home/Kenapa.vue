<template>
  <section class="pt-2 md:pt-2 py-8 bg-[#E6E5E5]">
    <AtomsContainer>
      <div class="grid grid-cols-1 sm:grid-cols-1 md:grid-cols-1 gap-6 pt-8">
        <div class="md:py-2 lg:py-4 relative min-h-[180px]">
          <div class="absolute left-0 top-0 h-full w-full flex justify-end">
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
            <h3 class="text-center text-black text-3xl font-semibold">
              {{ homes?.why_title }}
            </h3>
          </div>
        </div>
      </div>

      <div
        class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-2 md:gap-6 pt-2 mt-[-120px] md:mt-[-100px]"
      >
        <div
          class="shadow-lg transform transition bg-[#ECF3FE] duration-300 ease-in-out hover:scale-105 py-10"
        >
          <!-- ICON CENTERED -->
          <div
            class="flex justify-center items-center text-black text-2xl mx-auto"
            v-if="homes?.why[0].image != ''"
          >
            <NuxtImg
              :src="homes?.why[0].image"
              alt="artikel.title"
              class="w-3/5"
            />
          </div>

          <h3
            class="mt-4 text-black-800 text-center dark:text-black-200 text-xl font-semibold"
          >
            {{ homes?.why[0].title }}
          </h3>
          <div
            class="pt-4 px-8 text-lg md:text-lg text-justify"
            v-html="homes?.why[0].description"
          ></div>
        </div>

        <div
          class="shadow-lg transform transition bg-[#ECF3FE] duration-300 ease-in-out hover:scale-105 py-10"
        >
          <!-- ICON CENTERED -->
          <div
            class="flex justify-center items-center text-black text-2xl mx-auto"
            v-if="homes?.why[1].image != ''"
          >
            <NuxtImg
              :src="homes?.why[1].image"
              alt="artikel.title"
              class="w-3/5"
            />
          </div>

          <h3
            class="mt-4 text-black-800 text-center dark:text-black-200 text-xl font-semibold"
          >
            {{ homes?.why[1].title }}
          </h3>
          <div
            class="pt-4 px-8 text-lg md:text-lg text-justify"
            v-html="homes?.why[1].description"
          ></div>
        </div>

        <div
          class="shadow-lg transform transition bg-[#ECF3FE] duration-300 ease-in-out hover:scale-105 py-10"
        >
          <!-- ICON CENTERED -->
          <div
            class="flex justify-center items-center text-black text-2xl mx-auto"
            v-if="homes?.why[2].image != ''"
          >
            <NuxtImg
              :src="homes?.why[2].image"
              alt="artikel.title"
              class="w-3/5"
            />
          </div>

          <h3
            class="mt-4 text-black-800 text-center dark:text-black-200 text-xl font-semibold"
          >
            {{ homes?.why[2].title }}
          </h3>
          <div
            class="pt-4 px-8 text-lg md:text-lg text-justify"
            v-html="homes?.why[2].description"
          ></div>
        </div>

        <div
          class="shadow-lg transform transition bg-[#ECF3FE] duration-300 ease-in-out hover:scale-105 py-10"
        >
          <!-- ICON CENTERED -->
          <div
            class="flex justify-center items-center text-black text-2xl mx-auto"
            v-if="homes?.why[3].image != ''"
          >
            <NuxtImg
              :src="homes?.why[3].image"
              alt="artikel.title"
              class="w-3/5"
            />
          </div>

          <h3
            class="mt-4 text-black-800 text-center dark:text-black-200 text-xl font-semibold"
          >
            {{ homes?.why[3].title }}
          </h3>
          <div
            class="pt-4 px-8 text-lg md:text-lg text-justify"
            v-html="homes?.why[3].description"
          ></div>
        </div>

        <div
          class="shadow-lg transform transition bg-[#ECF3FE] duration-300 ease-in-out hover:scale-105 py-10"
        >
          <!-- ICON CENTERED -->
          <div
            class="flex justify-center items-center text-black text-2xl mx-auto"
            v-if="homes?.why[4].image != ''"
          >
            <NuxtImg
              :src="homes?.why[4].image"
              alt="artikel.title"
              class="w-3/5"
            />
          </div>

          <h3
            class="mt-4 text-black-800 text-center dark:text-black-200 text-xl font-semibold"
          >
            {{ homes?.why[4].title }}
          </h3>
          <div
            class="pt-4 px-8 text-lg md:text-lg text-justify"
            v-html="homes?.why[4].description"
          ></div>
        </div>

        <div
          class="shadow-lg transform transition bg-[#ECF3FE] duration-300 ease-in-out hover:scale-105 py-10"
        >
          <!-- ICON CENTERED -->
          <div
            class="flex justify-center items-center text-black text-2xl mx-auto"
            v-if="homes?.why[5].image != ''"
          >
            <NuxtImg
              :src="homes?.why[5].image"
              alt="artikel.title"
              class="w-3/5"
            />
          </div>

          <h3
            class="mt-4 text-black-800 text-center dark:text-black-200 text-xl font-semibold"
          >
            {{ homes?.why[5].title }}
          </h3>
          <div
            class="pt-4 px-8 text-lg md:text-lg text-justify"
            v-html="homes?.why[5].description"
          ></div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>

<script setup lang="ts">
import { useRoute, useRouter } from "vue-router";
import { ref, onMounted } from "vue";

import { getSetting } from "@/composables/utils";

const homes = ref<any>(null);

onMounted(async () => {
  homes.value = await getSetting();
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
