<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { ref, onMounted, computed } from 'vue'; // Pastikan computed diimport

const router = useRouter();

interface Product {
  id: string;
  title: string;
  content: string;
  slug: string;
  image: string;
  category: string; // Tambahkan properti kategori
}

// State untuk Product
const products = ref<Product[]>([]);

// State untuk Kategori
const categories = ref(['Makanan', 'Minuman', 'Paket']);
const selectedCategory = ref('Makanan'); // Kategori default yang dipilih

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
const fetchProducts = async () => {
  try {
    const response = await fetch('https://cms-katering.karuhundeveloper.com/api/product/list/1', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      }
    });
    const data = await response.json();

    if (data && data.data && Array.isArray(data.data)) {
      products.value = data.data.map((item: any) => ({
        id: item.id,
        title: item.title,
        content: item.content, // Asumsi konten adalah HTML atau teks biasa
        slug: item.slug, // Asumsi konten adalah HTML atau teks biasa
        image: `${item.media[0]?.original_url || 'placeholder-image.jpg'}`, // Pastikan base URL sesuai kebutuhan & fallback image
        category: item.category_name || categories.value[Math.floor(Math.random() * (categories.value.length - 1)) + 1],
      }));
    } else {
      console.error('Format data tidak sesuai:', data);
    }

  } catch (error) {
    console.error('Gagal memuat data product:', error);
  }
};

// Panggil API saat mount
onMounted(() => {
  fetchProducts();
});

// Method untuk memilih kategori
const selectCategory = (category: string) => {
  selectedCategory.value = category;
  currentPage.value = 1; // Reset ke halaman pertama saat kategori berubah
};

// Computed property untuk memfilter product berdasarkan kategori yang dipilih
const filteredProducts = computed(() => {
  if (selectedCategory.value === 'Makanan') {
    return products.value;
  }
  return products.value.filter(product => product.category === selectedCategory.value);
});

// Pagination logika
const totalPages = computed(() => Math.ceil(filteredProducts.value.length / itemsPerPage));
const nextPage = () => { if (currentPage.value < totalPages.value) currentPage.value++; };
const prevPage = () => { if (currentPage.value > 1) currentPage.value--; };

// Pagination product
const paginatedProducts = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredProducts.value.slice(start, start + itemsPerPage);
});

// Fungsi Navigasi
const goToProduct = (id: string) => {
  router.push(`/produk/${id}`);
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
        <div v-if="paginatedProducts.length > 0" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
          <div
            v-for="product in paginatedProducts"
            :key="product.id"
            class="bg-white p-4 rounded-xl shadow-lg transform transition duration-300 ease-in-out hover:scale-105 flex flex-col justify-between"
          >
            <div>
              <img
                :src="product.image"
                :alt="product.title"
                class="object-cover rounded-xl w-full h-48 opacity-0 animate-fade-in"
                @load="event => (event.target as HTMLImageElement).style.opacity = '1'" 
              />
              <h3 class="mt-4 text-black-800 dark:text-black-200 text-lg font-semibold truncate" :title="product.title">
                {{ product.title }}
              </h3>
              <div
                class="product-content text-black-600 dark:text-black-300 text-sm leading-relaxed pt-2"
                v-html="limitWords(product.content, 16)"
              ></div>
            </div>
            <br>
            <button
              class="mt-auto w-full px-4 py-2 bg-[#0151CA] text-white rounded-lg hover:bg-opacity-80 transition duration-300"
              @click="goToProduct(product.slug)"
            >
              Lihat Selengkapnya
            </button>
          </div>
        </div>
        <div v-else class="text-center py-10 text-gray-500 dark:text-gray-400">
            <p class="text-xl">Tidak ada product yang ditemukan untuk kategori "{{ selectedCategory }}".</p>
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