<template>
  <section class="pt-4 md:pt-2 py-8">
    <AtomsContainer>
      <div class="grid grid-cols-1 md:grid-cols-1 gap-10 xl:gap-14 relative">
        <div class="relative">
          <div class="relative md:mt-20">
            <div class="flex items-center gap-4">
              <AtomsTitle texte="Technology enabled apartment and villa management by BOOKAJA" />
            </div>
            <p
              class="pt-4 text-[#0E2B4E] dark:text-[#0E2B4E] text-lg md:text-xl"
            >
              Effortless returns on your investment property.
            </p>
            <p
              class="pt-6 text-[#0E2B4E] dark:text-[#0E2B4E] text-lg md:text-xl"
            >
              BOOKAJA is a professional property management company specialising in high-quality apartment and villas. We capitalise technology to deliver operational efficiency, revenue optimisation, and full transparency for property owners. BOOKAJA's model is proven to generate higher and more consistent rental income for property owners, while maintaining the quality of the property.
            </p>
            <p
              class="pt-6 text-[#0E2B4E] dark:text-[#0E2B4E] text-lg md:text-xl"
            >
              We are committed to building long-term partnerships with property owners. Our mission is to enhance and protect your investment, providing peace of mind while delivering superior financial performance.
            </p>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
  <section class="pt-4 md:pt-2 py-8">
    <AtomsContainer>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6 lg:gap-8">

        <div class="rounded-2xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 flex flex-col">
            <img src="/images/layanan-katering.png" class="w-full h-full">
            <div class="p-6 flex-grow">
                <h3 class="font-bold text-xl mb-2 text-[#0E2B4E] dark:text-[#0E2B4E]">Earn More</h3>
                <p class="text-[#0E2B4E] dark:text-[#0E2B4E] text-base leading-relaxed">
                    BOOKAJA delivers higher returns by leveraging the short-term rental model, utilizing multi-channel distribution model, direct marketing capability, and dynamic pricing.
                </p>
            </div>
        </div>

        <div class="rounded-2xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 flex flex-col">
            <img src="/images/layanan-katering.png" class="w-full h-full">
            <div class="p-6 flex-grow">
                <h3 class="font-bold text-xl mb-2 text-[#0E2B4E] dark:text-[#0E2B4E]">Transparency through technology</h3>
                <p class="text-[#0E2B4E] dark:text-[#0E2B4E] text-base leading-relaxed">
                    Real time access to reservations for property owners and digital lock capability to ensure transparency and safety.
                </p>
            </div>
        </div>

        <div class="rounded-2xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 flex flex-col">
            <img src="/images/layanan-katering.png" class="w-full h-full">
            <div class="p-6 flex-grow">
                <h3 class="font-bold text-xl mb-2 text-[#0E2B4E] dark:text-[#0E2B4E]">Hassle free</h3>
                <p class="text-[#0E2B4E] dark:text-[#0E2B4E] text-base leading-relaxed">
                    Our on the ground team of experienced professionals, with background in 5-star hotels, handles all aspects of property management, from marketing and guest relations to maintenance and financial reporting.
                </p>
            </div>
        </div>

        <div class="rounded-2xl overflow-hidden shadow-lg transition-transform duration-300 hover:scale-105 flex flex-col">
            <img src="/images/layanan-katering.png" class="w-full h-full">
            <div class="p-6 flex-grow">
                <h3 class="font-bold text-xl mb-2 text-[#0E2B4E] dark:text-[#0E2B4E]">Professional staging and photography</h3>
                <p class="text-[#0E2B4E] dark:text-[#0E2B4E] text-base leading-relaxed">
                    Beyond traditional property management, BOOKAJA revitalizes your property through styling, decorations, and professional photography to maximise the value of your property.
                </p>
            </div>
        </div>

        </div>
    </AtomsContainer>
  </section>
</template>

<script setup lang="ts">
import { useRoute, useRouter } from "vue-router";
import { ref, onMounted } from "vue";
import { getSetting } from "@/composables/utils";

const home = ref<any>(null);
onMounted(async () => {
  home.value = await getSetting();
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
