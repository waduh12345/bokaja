<template>
  <section class="pt-4 md:pt-2 py-8">
    <AtomsContainer>
      <div class="grid grid-cols-1 md:grid-cols-1 gap-10 xl:gap-14 relative">
        <div class="relative">
          <div class="relative md:mt-20">
            <div class="flex items-center gap-4">
              <AtomsTitle texte="Privacy Policy" />
            </div>
            <div
              class="pt-4 text-[#0E2B4E] dark:text-[#0E2B4E] text-lg md:text-lg"
              v-html="setting?.term_of_service"
            >
            </div>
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
