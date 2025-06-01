<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { ref, onMounted } from 'vue';
const router = useRouter();

interface Gallery {
  id: string;
  title: string;
  content: string;
  image: string;
  slug: string;
}

// Pagination
const currentPage = ref(1);
const itemsPerPage = 9;
const gallerys = ref<Gallery[]>([]);

// ✅ Helper function untuk limit kata
const limitWords = (text: string, maxWords: number) => {
  const words = text.split(' ');
  if (words.length <= maxWords) return text;
  return words.slice(0, maxWords).join(' ') + '...';
};

// Fetch API
const fetchGallerys = async () => {
  try {
    const response = await fetch('https://cms.globalindojakarta.com/api/gallery', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      }
    });
    const data = await response.json();

    if (data && data.data && Array.isArray(data.data)) {
      gallerys.value = data.data.map((item: any) => ({
        id: item.id,
        title: item.title,
        image: `${item.media[0].original_url}`, // Pastikan base URL sesuai kebutuhan
      }));
    } else {
      console.error('Format data tidak sesuai:', data);
    }

  } catch (error) {
    console.error('Gagal memuat data gallery:', error);
  }
};


// Panggil API saat mount
onMounted(() => {
  fetchGallerys();
});

const filteredGallerys = computed(() => {
  return gallerys.value
});

// Pagination logika
const totalPages = computed(() => Math.ceil(filteredGallerys.value.length / itemsPerPage));
const nextPage = () => { if (currentPage.value < totalPages.value) currentPage.value++; };
const prevPage = () => { if (currentPage.value > 1) currentPage.value--; };

// Pagination gallery
const paginatedGallerys = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredGallerys.value.slice(start, start + itemsPerPage);
});


// Fungsi Navigasi
const goToGallery = (slug: string) => {
  router.push(`/gallery/${slug}`);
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
</style>


<template>
  <section class="py-8" id="profile">
    <AtomsContainer>
      <!-- FILTER & EVENT LIST -->
      <div class="">
        <div class="mt-2 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-6">
          <div 
              v-for="gallery in paginatedGallerys"
              :key="gallery.id"
              class="bg-white p-4 rounded-xl shadow-lg transform transition duration-300 ease-in-out hover:scale-105 flex flex-col justify-between"
          >
              <div>
                  <img 
                      :src="gallery.image" 
                      :alt="gallery.title" 
                      class="object-cover rounded-xl w-full h-40 opacity-0 animate-fade-in transition duration-500 ease-in-out"
                  />
                  <h3 class="mt-4 text-black-800 dark:text-black-200 text-lg text-center font-semibold">
                      {{ gallery.title }}
                  </h3>
              </div>
          </div>
        </div>

        <!-- Pagination -->
        <div class="mt-6 flex justify-center gap-4">
          <button 
            @click="prevPage" 
            :disabled="currentPage === 1" 
            class="px-4 py-2 bg-black-300 dark:bg-black-700 text-black-800 dark:text-black rounded-md disabled:opacity-50"
          >
            Previous
          </button>
          <button 
            @click="nextPage" 
            :disabled="currentPage === totalPages" 
            class="px-4 py-2 bg-black-300 dark:bg-black-700 text-black-800 dark:text-black rounded-md disabled:opacity-50"
          >
            Next
          </button>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>
