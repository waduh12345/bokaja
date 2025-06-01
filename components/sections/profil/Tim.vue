<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { ref, onMounted } from 'vue';
const router = useRouter();

interface Team {
  id: string;
  name: string;
  description: string;
  position: string;
  image: string;
}

// Pagination
const currentPage = ref(1);
const itemsPerPage = 9;
const teams = ref<Team[]>([]);

// ✅ Helper function untuk limit kata
const limitWords = (text: string, maxWords: number) => {
  const words = text.split(' ');
  if (words.length <= maxWords) return text;
  return words.slice(0, maxWords).join(' ') + '...';
};

// Fetch API
const fetchTeams = async () => {
  try {
    const response = await fetch('https://cms.globalindojakarta.com/api/team', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      }
    });
    const data = await response.json();

    if (data && data.data && Array.isArray(data.data)) {
      teams.value = data.data.map((item: any) => ({
        id: item.id,
        name: item.name,
        position: item.position,
        description: item.description,
        image: `${item.media[0].original_url}`, // Pastikan base URL sesuai kebutuhan
      }));
    } else {
      console.error('Format data tidak sesuai:', data);
    }

  } catch (error) {
    console.error('Gagal memuat data team:', error);
  }
};


// Panggil API saat mount
onMounted(() => {
  fetchTeams();
});

const filteredTeams = computed(() => {
  return teams.value
});

// Pagination logika
const totalPages = computed(() => Math.ceil(filteredTeams.value.length / itemsPerPage));
const nextPage = () => { if (currentPage.value < totalPages.value) currentPage.value++; };
const prevPage = () => { if (currentPage.value > 1) currentPage.value--; };

// Pagination team
const paginatedTeams = computed(() => {
  const start = (currentPage.value - 1) * itemsPerPage;
  return filteredTeams.value.slice(start, start + itemsPerPage);
});


// Fungsi Navigasi
const goToTeam = (slug: string) => {
  router.push(`/team/${slug}`);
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
  <section class="py-20" id="profile">
    <AtomsContainer>
      <!-- FILTER & EVENT LIST -->
      <div class="">
        <div class="mt-5 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-4 gap-6">
          <div 
              v-for="team in paginatedTeams"
              :key="team.id"
              class="bg-white p-4 rounded-xl shadow-lg transform transition duration-300 ease-in-out hover:scale-105 flex flex-col justify-between"
          >
              <div>
                  <img 
                      :src="team.image" 
                      :alt="team.name" 
                      class="object-cover rounded-xl w-full h-4/5 opacity-0 animate-fade-in transition duration-500 ease-in-out"
                  />
                  <h3 class="mt-4 text-black-800 dark:text-black-200 text-xl font-semibold text-center">
                      {{team.name}}
                  </h3>
                  <h3 class="text-black-800 dark:text-black-200 text-lg text-center">
                      {{team.position}}
                  </h3>
              </div>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>
