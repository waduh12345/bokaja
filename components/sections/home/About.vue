<template>
  <section class="py-12">
    <AtomsContainer>
      <div class="grid md:grid-cols-2 gap-10 xl:gap-14 relative">
        <div class="flex md:h-full">
          <div class="w-full md:h-full rounded-3xl shadow-lg shadow-box-shadow">
            <img
              src="/images/penjelasan-singkat.png"
              alt="Karuhun Developer"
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
            <AtomsTitle :texte="setting?.title" id="about" />
            <p
              class="pt-6 text-black-700 dark:text-black-300 text-xl md:text-xl text-justify"
            >
              PRODUCT DIGITAL adalah penyedia solusi makanan sehat harian dan
              katering yang lahir dari semangat untuk membuat gaya hidup sehat
              lebih mudah, lezat, dan menyenangkan bagi semua orang. Kami
              percaya bahwa makanan bernutrisi adalah kunci utama untuk energi,
              vitalitas, dan kebahagiaan jangka panjang. Filosofi kami berakar
              pada penggunaan bahan-bahan alami secara utuh (whole foods), di
              mana setiap hidangan dirancang tidak hanya untuk memanjakan lidah
              tetapi juga untuk menutrisi tubuh secara optimal, mendukung Anda
              mencapai versi terbaik diri Anda.
            </p>
            <p
              class="pt-4 text-black-700 dark:text-black-300 text-xl md:text-xl text-justify"
            >
              Keunggulan utama PRODUCT DIGITAL terletak pada dedikasi kami
              terhadap kualitas dan kemurnian. Kami hanya menggunakan
              bahan-bahan segar pilihan, sebisa mungkin mengutamakan produk
              organik lokal, dan meraciknya melalui resep-resep inovatif yang
              kaya rasa namun tetap seimbang gizinya. Yang terpenting, semua
              sajian kami dijamin bebas dari MSG, pengawet, pewarna buatan, dan
              pemanis artifisial, serta diproses dengan standar higienis
              tertinggi untuk memastikan Anda mendapatkan manfaat terbaik dari
              setiap gigitan.
            </p>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted } from "vue";
import { getSetting } from "@/composables/utils";

const setting = ref<any>(null);

onMounted(async () => {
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
