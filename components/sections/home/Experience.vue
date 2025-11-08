<script lang="ts" setup>
import { ref, computed, onMounted } from 'vue'; // onUnmounted tidak digunakan
import { useCookie, useState } from '#app';
// import { useRoute, useRouter } from "vue-router"; // Tidak digunakan di snippet ini

// Import Swiper
import { Swiper, SwiperSlide } from 'swiper/vue';
import { Navigation, Pagination } from 'swiper/modules'; // Pagination bisa opsional jika hanya ingin tombol next/prev

// Import Swiper styles
import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/pagination'; // Jika menggunakan pagination dots

// --- Language Management (diasumsikan tidak relevan langsung dengan permintaan slider, jadi dibiarkan) ---
const langCookie = useCookie<"id" | "en">("currentLanguage", {
  default: () => "id",
});
const currentLanguage = useState<"id" | "en">(
  "currentLanguage",
  () => langCookie.value
);
// ... (sisa logika language management)

// --- Navigation Data (diasumsikan tidak relevan langsung, jadi dibiarkan) ---
// ... (socialLinks, topRightNavLinks, authLinks, mainCategories, searchQuery)


interface Program {
  id: string;
  name: string;
  description: string;
  image: string;
  category?: string;
  price?: string;
}

const programs = ref<Program[]>([]);
const isLoading = ref(true); // Tambahkan state loading

// Filter states

// Helper function untuk limit kata (opsional, bisa dihapus jika tidak dipakai di card)
// const limitWords = (text: string, maxWords: number) => { ... };

const fetchPrograms = async () => {
  isLoading.value = true;
  try {
    const response = await fetch(
      "https://cms-katering.karuhundeveloper.com/api/program/category?limit=30",
      {
        method: "GET",
        headers: {
          "Content-Type": "application/json",
        },
      }
    );
    const data = await response.json();
    if (data && data.data && Array.isArray(data.data)) {
      const availableCategories = ['Website', 'Mobile', 'UI/UX Design', 'Kelas'];
      programs.value = data.data.map((item: any, index: number) => ({
        id: item.id,
        name: item.name,
        description: item.description,
        image: item.media?.[0]?.original_url || '/images/product-01.jpg', // Fallback image
        category: item.category_name || availableCategories[index % availableCategories.length],
        price: item.price || (Math.floor(Math.random() * 20) + 1) * 100000, // Harga contoh
      }));
    } else {
      console.error("Format data tidak sesuai:", data);
      programs.value = [];
    }
  } catch (error) {
    console.error("Gagal memuat data program:", error);
    programs.value = [];
  } finally {
    isLoading.value = false;
  }
};

const filteredPrograms = computed(() => {
  let result = programs.value;


  // Placeholder untuk filter utama (New, Promotion)
  // Ini akan memerlukan logika sorting atau properti tambahan dari API
  // if (activeFilter.value === 'New') {
  //   // result = result.sort((a,b) => b.createdAt - a.createdAt) // jika ada createdAt
  // } else if (activeFilter.value === 'Promotion') {
  //   // result = result.filter(p => p.isPromotion) // jika ada flag promosi
  // }

  return result;
});

// Logika pagination lama (currentPage, itemsPerPage, totalPages, nextPage, prevPage, paginatedPrograms)
// sudah tidak diperlukan dan dihapus. Navigasi akan ditangani oleh Swiper.

onMounted(() => {
  fetchPrograms();
});

// Swiper modules
const swiperModules = [Navigation, Pagination];

</script>

<template>
  <section class="pt-4 md:pt-8 py-12">
    <AtomsContainer>
      <div class="flex flex-col md:flex-row justify-between md:items-center gap-4 mb-6 pt-2">
        <h3 class="text-black text-3xl md:text-5xl font-semibold text-center md:text-left">
          Experience the exceptional
        </h3>
        <div class="flex items-center justify-center md:justify-end gap-2 flex-wrap">
          
        </div>
      </div>

      <div v-if="isLoading" class="text-center py-10 text-gray-500 dark:text-gray-400">
        <p>Memuat produk...</p>
        </div>

      <div v-else-if="filteredPrograms.length > 0" class="relative">
        <Swiper
          :modules="swiperModules"
          :slides-per-view="1"
          :space-between="16"
          :navigation="true"
          :pagination="{ clickable: true, dynamicBullets: true }"
          :breakpoints="{
            // Responsive: 1 slide di mobile, 2 di tablet, 3 di desktop
            640: { slidesPerView: 2, slidesPerGroup: 2 },
            768: { slidesPerView: 2, slidesPerGroup: 2 },
            1024: { slidesPerView: 2, slidesPerGroup: 2 },
            // Untuk layar lebih besar bisa tambahkan slidesPerView: 4, slidesPerGroup: 4
            // 1280: { slidesPerView: 4, slidesPerGroup: 4 },
            // 1536: { slidesPerView: 5, slidesPerGroup: 5 },
          }"
          class="pb-10"
        >
          <SwiperSlide
            v-for="program in filteredPrograms"
            :key="program.id"
            class="h-auto"
          >
            <div
              class="group rounded-xl bg-white dark:bg-white shadow-lg transform transition duration-300 ease-in-out flex flex-col justify-between overflow-hidden h-full"
            >
              <div class="aspect-w-1 aspect-h-1 w-full relative">
                <img
                  src="https://storage.googleapis.com/kz-prod-image-bucket/usps/an-inviting-escape.jpg"
                  :alt="program.name"
                  class="object-cover w-full h-full opacity-0 animate-fade-in transition duration-500 ease-in-out"
                  @error="event => { if (event.target) (event.target as HTMLImageElement).src = '/images/product-01.jpg'; }"
                  @load="event => { if (event.target) (event.target as HTMLImageElement).style.opacity = '1'; }"
                />

                <div class="absolute inset-0 bg-black bg-opacity-50 transition-opacity duration-300 ease-in-out group-hover:bg-opacity-60"></div>

                <div class="absolute inset-0 flex items-center justify-center p-4 text-center opacity-100 group-hover:opacity-0 transition-all duration-300 ease-in-out">
                  <h3 class="text-white text-3xl font-semibold leading-tight" style="text-shadow: 1px 1px 3px rgba(0,0,0,0.7);">
                    An inviting escape
                  </h3>
                </div>

                <div class="absolute top-12 left-8 p-4 px-12 opacity-0 group-hover:opacity-100 transition-all duration-300 ease-in-out group-hover:translate-y-0 translate-y-4">
                  <h4 class="text-white text-3xl font-bold" style="text-shadow: 1px 1px 2px rgba(0,0,0,0.5);">
                    An inviting escape
                  </h4>
                  <p class="text-gray-200 text-lg mt-4" style="text-shadow: 1px 1px 2px rgba(0,0,0,0.5);">
                    BOOKAJA offers the best of both worlds – the reliability and service of a great hotel, with the warmth and comfort of home. Choose from the finest neighborhoods in Indonesia and find your perfect haven. At BOOKAJA, we believe that good travel starts with feeling at home. Welcome to your inviting escape.
                  </p>
                </div>
              </div>
            </div>
          </SwiperSlide>
        </Swiper>
        </div>
      <div v-else class="text-center py-10 text-gray-500 dark:text-gray-400">
        <p>Tidak ada produk yang cocok dengan filter Anda.</p>
      </div>

      </AtomsContainer>
  </section>
</template>

<style scoped>
/* CSS untuk fade-in tetap sama */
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
  opacity: 0; /* Start with opacity 0 for animation */
}

/* Styling tambahan untuk select dropdown agar konsisten dengan tombol */
select {
  -webkit-appearance: none;
  -moz-appearance: none;
  appearance: none;
  /* Tambahkan padding dan style lain agar mirip tombol */
  /* padding-right: 2.5rem; /* ruang untuk ikon panah */
}

/* Styling untuk Swiper agar navigasi dan pagination terlihat baik */
:deep(.swiper-button-next),
:deep(.swiper-button-prev) {
  color: #fb923c; /* Warna oranye, sesuaikan */
  background-color: rgba(255, 255, 255, 0.7);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  box-shadow: 0 2px 10px rgba(0,0,0,0.1);
}
:deep(.swiper-button-next::after),
:deep(.swiper-button-prev::after) {
  font-size: 16px;
  font-weight: bold;
}

:deep(.swiper-pagination-bullet) {
  background-color: #fb923c; /* Warna oranye */
  opacity: 0.5;
}
:deep(.swiper-pagination-bullet-active) {
  opacity: 1;
}
:deep(.swiper-container) {
  padding-bottom: 40px; /* Ruang untuk pagination dots */
}

.swiper-slide {
  height: auto !important; /* Pastikan slide menyesuaikan tinggi konten */
  display: flex; /* Untuk memastikan konten di dalam slide bisa diatur */
  flex-direction: column; /* Agar konten di dalam slide tersusun vertikal */
}
</style>