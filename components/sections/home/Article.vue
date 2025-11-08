<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { ref, onMounted } from 'vue';
const router = useRouter();

interface Blog {
  id: string;
  title: string;
  category: string;
  content: string;
  image: string;
  slug: string;
}

// Pagination
const currentPage = ref(1);
const itemsPerPage = 3;
const blogs = ref<Blog[]>([]);

// ✅ Helper function untuk limit kata
const limitWords = (text: string, maxWords: number) => {
  const words = text.split(' ');
  if (words.length <= maxWords) return text;
  return words.slice(0, maxWords).join(' ') + '...';
};

// Fetch API
const fetchBlogs = async () => {
  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/web/articles?paginate=3', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      }
    });
    const data = await response.json();

    if (data && data.data.data && Array.isArray(data.data.data)) {
      blogs.value = data.data.data.map((item: any) => ({
        id: item.id,
        title: item.title,
        category: item.article_category.slug,
        content: item.content,
        slug: item.slug,
        image: item?.media?.[0]?.original_url || '/images/slider-bugarrasa.png', 
      }));
    } else {
      console.error('Format data tidak sesuai:', data);
    }

  } catch (error) {
    console.error('Gagal memuat data blog:', error);
  }
};


// Panggil API saat mount
onMounted(() => {
  fetchBlogs();
});

const filteredBlogs = computed(() => {
  return blogs.value
});

// Pagination logika
const totalPages = computed(() => Math.ceil(filteredBlogs.value.length / itemsPerPage));
const nextPage = () => { if (currentPage.value < totalPages.value) currentPage.value++; };
const prevPage = () => { if (currentPage.value > 1) currentPage.value--; };

// Pagination blog
const paginatedBlogs = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredBlogs.value.slice(start, start + itemsPerPage);
});


// Fungsi Navigasi
const goToBlog = (category: string, slug: string) => {
  router.push(`/article/${slug}?category=${category}`);
};

</script>

<template>
  <section class="pt-4 md:mt-0 md:pt-8 py-12">
    <AtomsContainer>
      <div class="flex flex-col md:flex-row justify-between md:items-center gap-4 mb-2 md:mb-6 pt-2">
        <h3 class="text-[#0E2B4E] text-3xl md:text-5xl font-semibold text-center md:text-left">
          Our articles
        </h3>
      </div>
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
          <div 
              v-for="blog in paginatedBlogs"
              :key="blog.id"
              class="bg-white p-4 rounded-xl shadow-lg transform transition duration-300 ease-in-out hover:scale-105 flex flex-col justify-between"
          >
              <div>
                  <img 
                      :src="blog.image" 
                      :alt="blog.title" 
                      class="object-cover rounded-xl w-full h-40 opacity-0 animate-fade-in transition duration-500 ease-in-out"
                  />
                  <h3 class="mt-4 text-[#0E2B4E] dark:text-[#0E2B4E] text-lg font-semibold">
                      {{ blog.title }}
                  </h3>
                  <div
                    class="blog-content text-black-600 dark:text-black-300 text-md leading-relaxed pt-4"
                    v-html="limitWords(blog.content, 16)"
                  ></div>
              </div>
              <br>
              <button 
                  class="mt-auto px-4 py-2 bg-[#0E2B4E] text-white rounded-lg hover:bg-opacity-80 transition duration-300"
                  @click="goToBlog(blog.category, blog.slug)"
              >
                  Lihat Selengkapnya
              </button>
          </div>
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