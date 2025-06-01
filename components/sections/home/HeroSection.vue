<script setup lang="ts">
import { Swiper, SwiperSlide } from "swiper/vue";
import { Autoplay, Pagination, Navigation } from "swiper/modules";
// useRoute dan useRouter tidak digunakan dalam snippet ini, bisa dihapus jika tidak ada penggunaan lain
// import { useRoute, useRouter } from 'vue-router';
import { ref } from "vue"; // onMounted tidak digunakan, bisa dihapus

import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";
import "swiper/css/autoplay";

// Definisikan tipe untuk item slider agar lebih jelas
interface SliderItem {
  id: number;
  image: string;
  image_mobile: string;
  title?: string; // Tambahkan title (opsional)
  description?: string; // Tambahkan description (opsional)
}

const slider = ref<SliderItem[]>([]);

const url = "https://cms.globalindojakarta.com/api/slider";

try {
  const response = await fetch(url, {
    method: "GET",
    headers: {
      "Content-Type": "application/json",
    },
  });

  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }

  const result = await response.json();

  if (result && Array.isArray(result.data)) {
    slider.value = result.data.map((item: any) => ({
      id: item.id,
      image: item.image,
      image_mobile: item.image_mobile,
      title: item.title || `Judul Slide ${item.id}`, // Fallback jika title tidak ada
      description:
        item.description || `Deskripsi singkat untuk slide ${item.id}.`, // Fallback jika description tidak ada
    }));
  } else {
    console.error(
      "Format data tidak sesuai atau data tidak ditemukan:",
      result
    );
    // Sediakan data fallback jika API gagal atau format tidak sesuai
    slider.value = [
      {
        id: 1,
        image:
          "https://via.placeholder.com/1920x1080/FF0000/FFFFFF?text=Desktop+Fallback+1",
        image_mobile:
          "https://via.placeholder.com/800x1200/FF0000/FFFFFF?text=Mobile+Fallback+1",
        title: "Contoh Judul 1",
        description: "Ini adalah contoh deskripsi untuk slide pertama.",
      },
      {
        id: 2,
        image:
          "https://via.placeholder.com/1920x1080/00FF00/FFFFFF?text=Desktop+Fallback+2",
        image_mobile:
          "https://via.placeholder.com/800x1200/00FF00/FFFFFF?text=Mobile+Fallback+2",
        title: "Contoh Judul 2",
        description: "Ini adalah contoh deskripsi untuk slide kedua.",
      },
    ];
  }
} catch (error) {
  console.error("Gagal mengambil data slider:", error);
  // Sediakan data fallback jika fetch gagal
  slider.value = [
    {
      id: 1,
      image:
        "https://via.placeholder.com/1920x1080/CCCCCC/000000?text=Desktop+Error+1",
      image_mobile:
        "https://via.placeholder.com/800x1200/CCCCCC/000000?text=Mobile+Error+1",
      title: "Error Judul 1",
      description: "Gagal memuat deskripsi slide pertama.",
    },
    {
      id: 2,
      image:
        "https://via.placeholder.com/1920x1080/AAAAAA/000000?text=Desktop+Error+2",
      image_mobile:
        "https://via.placeholder.com/800x1200/AAAAAA/000000?text=Mobile+Error+2",
      title: "Error Judul 2",
      description: "Gagal memuat deskripsi slide kedua.",
    },
  ];
}
</script>

<template>
  <section class="relative w-full min-h-screen h-screen">
    <Swiper
      :modules="[Autoplay, Pagination, Navigation]"
      :slides-per-view="1"
      :loop="true"
      :autoplay="{ delay: 3000, disableOnInteraction: false }"
      :pagination="{ clickable: true }"
      :navigation="true"
      class="w-full h-full"
      style="height: 100vh"
    >
      <SwiperSlide
        v-for="slide in slider"
        :key="slide.id"
        class="relative w-full h-full bg-gray-200"
      >
        <div class="w-full h-full hidden md:block">
          <img
            src="/images/slider-bugarrasa.png"
            :alt="slide.title || 'Slider Image Desktop'"
            class="w-full h-full object-cover"
            style="filter: brightness(50%)"
            @error="
              (e) => {
                e.target.src =
                  'https://via.placeholder.com/1920x1080/EEEEEE/AAAAAA?text=Gambar+Desktop+Error';
              }
            "
          />
          <div class="absolute inset-0 flex items-center justify-center p-2">
            <div
              class="p-4 sm:p-6 rounded-2xl text-left max-w-xs sm:max-w-6xl mx-auto shadow-lg"
            >
              <h2
                v-if="slide.title"
                class="text-xl sm:text-6xl font-semibold text-white mb-1 sm:mb-2"
              >
                Nikmati Lezatnya Hidup Sehat Setiap Hari Bersama <br />BUGARRASA
                KATERING
              </h2>
              <p class="text-lg sm:text-2xl text-white text-left pt-12">
                Raih energi optimal dan cita rasa istimewa dalam setiap hidangan
                kami. BugarRasa Katering hadir dengan pilihan makanan sehat,
                segar, dan lezat, diracik dengan bahan alami terbaik. Solusi
                praktis untuk gaya hidup sehat Anda
              </p>
            </div>
          </div>
        </div>

        <div class="w-full h-full block md:hidden relative">
          <img
            src="/images/slider-mobile-bugarrasa.png"
            :alt="slide.title || 'Slider Image Mobile'"
            class="w-full h-full object-cover"
            style="filter: brightness(50%)"
            @error="
              (e) => {
                e.target.src =
                  'https://via.placeholder.com/800x1200/EEEEEE/AAAAAA?text=Gambar+Mobile+Error';
              }
            "
          />
          <div class="absolute inset-0 flex items-center justify-center p-2">
            <div
              class="p-4 sm:p-6 rounded-2xl text-left max-w-xs sm:max-w-sm mx-auto shadow-lg"
            >
              <h2
                v-if="slide.title"
                class="text-2xl sm:text-2xl font-bold text-white mb-1 sm:mb-2"
              >
                {{ slide.title }}
              </h2>
              <div
                class="pt-8 text-xl sm:text-sm text-white text-left"
                v-html="slide?.description"
              ></div>
            </div>
          </div>
        </div>
      </SwiperSlide>
    </Swiper>
  </section>
</template>

<style scoped>
/* Styling untuk Swiper Pagination agar lebih terlihat di berbagai background */
:deep(.swiper-pagination-bullet) {
  background-color: rgba(255, 255, 255, 0.7);
  opacity: 1;
  width: 10px;
  height: 10px;
}

:deep(.swiper-pagination-bullet-active) {
  background-color: #ffffff;
}

/* Styling untuk Swiper Navigation Buttons agar lebih terlihat */
:deep(.swiper-button-prev),
:deep(.swiper-button-next) {
  color: #ffffff; /* Warna ikon panah */
  background-color: rgba(0, 0, 0, 0.3); /* Latar belakang semi-transparan */
  width: 40px; /* Lebar tombol */
  height: 40px; /* Tinggi tombol */
  border-radius: 50%; /* Membuat tombol menjadi lingkaran */
  transition: background-color 0.3s ease;
}

:deep(.swiper-button-prev::after),
:deep(.swiper-button-next::after) {
  font-size: 18px; /* Ukuran ikon panah */
  font-weight: bold;
}

:deep(.swiper-button-prev:hover),
:deep(.swiper-button-next:hover) {
  background-color: rgba(0, 0, 0, 0.5); /* Latar belakang saat hover */
}

/* Posisi tombol navigasi sedikit ke dalam dari tepi */
:deep(.swiper-button-prev) {
  left: 20px;
}
:deep(.swiper-button-next) {
  right: 20px;
}

/* Pastikan elemen Swiper memiliki z-index jika ada elemen lain yang overlapping */
.swiper {
  z-index: 0;
}
</style>
