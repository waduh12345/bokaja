<template>
  <section class="relative w-full  overflow-hidden flex flex-col items-center justify-center p-4">
    <img class="absolute top-0 left-0 w-full h-full object-cover" src="https://www.kozystay.com/assets/9-kana-village-villa-a-Db_fsMNr.jpg" style="filter: brightness(80%)">
    <div class="absolute inset-0 bg-black bg-opacity-40"></div>
    <div class="relative z-10 text-center text-white mb-40 mt-40">
      <h3 class="text-4xl md:text-5xl font-bold leading-tight drop-shadow-lg">Redefining your stay</h3>
      <h5 class="text-lg md:text-xl mt-3 drop-shadow-lg max-w-2xl mx-auto">From urban apartments to serene villas, where hotel quality meets the comfort of home.</h5>
    </div>
  </section>
</template>
<script setup lang="ts">
  import {
    ref,
    onMounted
  } from 'vue';
  import {
    getSetting
  } from "@/composables/utils";
  const setting = ref < any > (null);
  onMounted(async () => {
    setting.value = await getSetting();
  });
</script>