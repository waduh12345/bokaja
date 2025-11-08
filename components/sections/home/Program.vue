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

const router = useRouter();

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
  slug: string;
  description: string; // Tetap ada, mungkin berguna untuk halaman detail
  image: string;
  category?: string;
  price?: string;
  location?: string; // Properti baru
  rating?: number;   // Properti baru
  guestCapacity?: number; // Properti baru
}

const programs = ref<Program[]>([]);
const isLoading = ref(true); // Tambahkan state loading

// Filter states
const filterOptions = ref([]); // Anda mungkin ingin 'Terbaru', 'Promosi'
const activeFilter = ref();

const selectFilter = (filter: string) => {
  activeFilter.value = filter;
  // Jika menggunakan Swiper, tidak perlu reset currentPage. Swiper akan update otomatis.
};

// Helper function untuk limit kata (opsional, bisa dihapus jika tidak dipakai di card)
// const limitWords = (text: string, maxWords: number) => { ... };

const fetchPrograms = async () => {
  isLoading.value = true;
  try {
    const response = await fetch(
      "https://cms.bookaja.com/api/v1/building?orderBy=id&order=asc&paginate=3&page=1&is_featured=1",
      {
        method: "GET",
        headers: {
          "Content-Type": "application/json",
        },
      }
    );
    const data = await response.json();
    if (data && data.data && Array.isArray(data.data.data)) {
      const availableCategories = ['Website', 'Mobile', 'UI/UX Design', 'Kelas'];
      programs.value = data.data.data.map((item: any, index: number) => ({
        id: item.id,
        name: item.name,
        slug: item.slug,
        description: item.description, // Deskripsi tetap diambil
        image: item.room?.media[0]?.original_url || '/images/product-01.jpg',
        category: item.category_name || availableCategories[index % availableCategories.length], // Kategori masih relevan
        price: item.room?.daily_rate || (Math.floor(Math.random() * 20) + 1) * 1000000 + 500000, // Harga contoh (misal 500rb - 20.5jt)

        // Data Placeholder untuk properti baru:
        location: item.location || `Tabanan, Bali`, // Contoh placeholder lokasi
        rating: item.rating || parseFloat((Math.random() * (5.0 - 4.0) + 4.0).toFixed(1)), // Contoh rating 4.0 - 5.0
        guestCapacity: item.room?.capacity || Math.floor(Math.random() * 5) + 1, // Contoh kapasitas 1-5 tamu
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

const goToProduct = (slug: string) => {
  router.push(`/search/${slug}`);
};
// Swiper modules
const swiperModules = [Navigation, Pagination];

</script>

<template>
  <section class="pt-4 md:mt-0 md:pt-8 py-12">
    <AtomsContainer>
      <div class="flex flex-col md:flex-row justify-between md:items-center gap-4 mb-2 md:mb-6 pt-2">
        <h3 class="text-black text-3xl md:text-5xl font-semibold text-center md:text-left">
          Featured properties
        </h3>
        <div class="flex items-center justify-center md:justify-end gap-2 flex-wrap">
          <div class="relative">
            <!-- <div class="pointer-events-none absolute inset-y-0 right-0 flex items-center px-2 text-gray-700 dark:text-gray-200">
              <svg class="fill-current h-4 w-4" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 20 20"><path d="M9.293 12.95l.707.707L15.657 8l-1.414-1.414L10 10.828 5.757 6.586 4.343 8z"/></svg>
            </div> -->
          </div>


          <button
            v-for="filter in filterOptions"
            :key="filter"
            @click="selectFilter(filter)"
            :class="[
              'px-4 py-2 rounded-lg text-sm font-medium transition-colors duration-150 ease-in-out',
              activeFilter === filter
                ? 'bg-[#0E2B4E] text-white shadow-md'
                : 'bg-gray-100 text-gray-700 hover:bg-gray-200 dark:bg-gray-700 dark:text-gray-200 dark:hover:bg-gray-600',
            ]"
          >
            {{ filter }}
          </button>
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
            640: { slidesPerView: 2, slidesPerGroup: 2 },
            768: { slidesPerView: 2, slidesPerGroup: 2 }, // Anda bisa ubah ini jika perlu jadi 3 untuk tablet
            1024: { slidesPerView: 3, slidesPerGroup: 3 },
            1280: { slidesPerView: 3, slidesPerGroup: 3 } // Contoh tambahan untuk layar lebih besar
          }"
          class="pb-10"
        >
          <SwiperSlide
            v-for="program in filteredPrograms"
            :key="program.id"
            class="h-auto"
          >
            <div
              class="group rounded-xl bg-white dark:bg-white shadow-lg transform transition duration-300  flex flex-col justify-between overflow-hidden h-full"
            >
              <div class="aspect-w-1 aspect-h-1 w-full relative">
                <img
                  :src="program.image"
                  :alt="program.name"
                  class="object-cover w-full h-60 opacity-0 animate-fade-in transition duration-500 ease-in-out"
                  @error="event => { if (event.target) (event.target as HTMLImageElement).src = '/images/img-sample.png'; }"
                  @load="event => { if (event.target) (event.target as HTMLImageElement).style.opacity = '1'; }"
                  @click="goToProduct(program.slug)"
                />
                <div class="absolute bottom-0 left-0 right-0 p-3 bg-gradient-to-t from-black/60 via-black/40 to-transparent">
                  <h3 @click="goToProduct(program.slug)" class="text-white text-md lg:text-2xl font-semibold truncate" :title="program.name">
                    {{program.name}}
                  </h3>
                </div>
              </div>

              <div class="p-3 md:p-4 flex flex-col flex-grow">
                <div class="flex justify-between items-center text-lg text-gray-500 dark:text-gray-500 mb-1">
                  <span class="truncate" :title="program.location || 'Lokasi tidak diketahui'">
                    {{ program.location || "Lokasi Tidak Diketahui" }}
                  </span>
                  <div class="flex items-center flex-shrink-0 ml-2">
                    <svg class="w-4 h-4 text-yellow-400 fill-current mr-0.5" viewBox="0 0 20 20"><path d="M10 15l-5.878 3.09 1.123-6.545L.489 6.91l6.572-.955L10 .5l2.939 5.455 6.572.955-4.756 4.635 1.123 6.545z"/></svg>
                    <span>{{ program.rating ? program.rating.toFixed(1) : "N/A" }}</span>
                  </div>
                </div>

                <p class="text-lg text-gray-700 dark:text-gray-300 mb-2">
                  {{ program.guestCapacity || "N/A" }} Tamu
                </p>

                <div class="mt-auto">
                  <span class="text-[#0E2B4E] font-bold text-base md:text-xl">
                    {{ program.price ? new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(Number(program.price)) : 'Hubungi Kami' }}
                  </span>
                  <span class="text-md text-gray-500 dark:text-gray-400"> / malam</span>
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