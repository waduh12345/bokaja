<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { ref, onMounted, computed } from 'vue'; // Pastikan computed diimport

const router = useRouter();

interface Program {
  id: string;
  name: string;
  description: string;
  image: string;
  slug: string;
  category: string; // Tambahkan properti kategori
}

// State untuk Program
const programs = ref<Program[]>([]);

// State untuk Kategori
const categories = ref(['All', 'Prasmanan', 'Nasi Kotak', 'Stall Makanan']);
const selectedCategory = ref('All'); // Kategori default yang dipilih

// Pagination
const currentPage = ref(1);
const itemsPerPage = 9;

// ✅ Helper function untuk limit kata
const limitWords = (text: string, maxWords: number) => {
  if (!text) return ''; // Tambahkan pengecekan jika text null atau undefined
  const words = text.split(' ');
  if (words.length <= maxWords) return text;
  return words.slice(0, maxWords).join(' ') + '...';
};

// Fetch API
const fetchPrograms = async () => {
  try {
    const response = await fetch('https://cms-katering.karuhundeveloper.com/api/program/list/1', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      }
    });
    const data = await response.json();

    if (data && data.data && Array.isArray(data.data)) {
      programs.value = data.data.map((item: any) => ({
        id: item.id,
        name: item.name,
        description: item.description, // Asumsi konten adalah HTML atau teks biasa
        image: `${item.media[0]?.original_url || 'placeholder-image.jpg'}`,
        category: item.category_name || categories.value[Math.floor(Math.random() * (categories.value.length - 1)) + 1],
      }));
    } else {
      console.error('Format data tidak sesuai:', data);
    }

  } catch (error) {
    console.error('Gagal memuat data program:', error);
  }
};

// Panggil API saat mount
onMounted(() => {
  fetchPrograms();
});

// Method untuk memilih kategori
const selectCategory = (category: string) => {
  selectedCategory.value = category;
  currentPage.value = 1; // Reset ke halaman pertama saat kategori berubah
};

// Computed property untuk memfilter program berdasarkan kategori yang dipilih
const filteredPrograms = computed(() => {
  if (selectedCategory.value === 'All') {
    return programs.value;
  }
  return programs.value.filter(program => program.category === selectedCategory.value);
});

// Pagination logika
const totalPages = computed(() => Math.ceil(filteredPrograms.value.length / itemsPerPage));
const nextPage = () => { if (currentPage.value < totalPages.value) currentPage.value++; };
const prevPage = () => { if (currentPage.value > 1) currentPage.value--; };

// Pagination program
const paginatedPrograms = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredPrograms.value.slice(start, start + itemsPerPage);
});

// Fungsi Navigasi
const goToProgram = (id: string) => {
  router.push(`/layanan-katering/${id}`);
};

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

    /* Styling tambahan untuk tombol kategori aktif */
    .category-button-active {
        background-color: #0151CA !important;
        color: white !important;
    }
</style>

<template>
  <section class="py-8" id="profile">
    <AtomsContainer>
      <div class="mb-8 flex flex-wrap justify-center gap-2 sm:gap-4">
        <button
          v-for="category in categories"
          :key="category"
          @click="selectCategory(category)"
          :class="[
            'px-4 py-2 rounded-lg transition duration-300 ease-in-out text-sm sm:text-base font-medium',
            'focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-[#0151CA]',
            selectedCategory === category
              ? 'bg-[#0151CA] text-white'
              : 'bg-gray-200 text-gray-700 hover:bg-gray-300 dark:bg-gray-700 dark:text-gray-200 dark:hover:bg-gray-600'
          ]"
        >
          {{ category }}
        </button>
      </div>

      <div class="">
        <div v-if="paginatedPrograms.length > 0" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
          <div
            v-for="program in paginatedPrograms"
            :key="program.id"
            class="bg-white p-4 rounded-xl shadow-lg transform transition duration-300 ease-in-out hover:scale-105 flex flex-col justify-between"
          >
            <div>
              <img
                :src="program.image"
                :alt="program.name"
                class="object-cover rounded-xl w-full h-48 opacity-0 animate-fade-in"
                @load="event => (event.target as HTMLImageElement).style.opacity = '1'" 
              />
              <h3 class="mt-4 text-black-800 dark:text-black-200 text-lg font-semibold truncate" :name="program.name">
                {{ program.name }}
              </h3>
              <div
                class="program-description text-black-600 dark:text-black-300 text-sm leading-relaxed pt-2"
                v-html="limitWords(program.description, 16)"
              ></div>
            </div>
            <br>
            <button
              class="mt-auto w-full px-4 py-2 bg-[#0151CA] text-white rounded-lg hover:bg-opacity-80 transition duration-300"
              @click="goToProgram(program.id)"
            >
              Lihat Selengkapnya
            </button>
          </div>
        </div>
        <div v-else class="text-center py-10 text-gray-500 dark:text-gray-400">
            <p class="text-xl">Tidak ada program yang ditemukan untuk kategori "{{ selectedCategory }}".</p>
        </div>

        <div v-if="totalPages > 1" class="mt-8 flex justify-center gap-4">
          <button
            @click="prevPage"
            :disabled="currentPage === 1"
            class="px-4 py-2 bg-gray-200 dark:bg-gray-700 text-gray-700 dark:text-gray-200 rounded-md disabled:opacity-50 hover:bg-gray-300 dark:hover:bg-gray-600 transition duration-150"
          >
            Previous
          </button>
          <span class="px-4 py-2 text-gray-700 dark:text-gray-200">
            Page {{ currentPage }} of {{ totalPages }}
          </span>
          <button
            @click="nextPage"
            :disabled="currentPage === totalPages"
            class="px-4 py-2 bg-gray-200 dark:bg-gray-700 text-gray-700 dark:text-gray-200 rounded-md disabled:opacity-50 hover:bg-gray-300 dark:hover:bg-gray-600 transition duration-150"
          >
            Next
          </button>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>