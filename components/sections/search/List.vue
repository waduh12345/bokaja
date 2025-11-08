<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router';
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'; // Added 'watch'

const router = useRouter();

// --- STATE LAMA (PRODUCT KATERING) ---
// ... (Interface Program, programs, fetchPrograms, dll. dibiarkan apa adanya) ...

// --- STATE BARU UNTUK FILTER PROPERTI ---
// Data untuk Dropdown (akan diisi dari API)
const cities = ref<string[]>([]);
const districts = ref<Record<string, string[]>>({}); // Menggunakan Record<string, string[]> untuk mapping kota ke distrik
const allDistrictsData = ref<any[]>([]); // Untuk menyimpan semua data distrik mentah dari API

const selectedTags = ref<string[]>([]); // Misal: ['1', '2']
const selectedAmenities = ref<string[]>([]); // Misal: ['1', '2'] (menggunakan 'amenities' alih-alih 'armenities' jika itu typo)
const selectedFacilities = ref<string[]>([]); // Misal: ['1', '2']
const selectedBuildingType = ref(''); // Misal: '1' (ID dari jenis bangunan)
const isFeatured = ref(0); // 0 untuk false, 1 untuk true. Default 0 seperti contoh URL.

// State untuk Nilai Filter
const selectedCity = ref('');
const selectedDistrict = ref('');
const checkinDate = ref('');
const checkoutDate = ref('');
const guests = ref({
  adults: 1,
  children: 0,
  infants: 0
});

const isGuestDropdownOpen = ref(false);
const isMoreFiltersModalOpen = ref(false);

const tempBedrooms = ref(0);
const tempBeds = ref(0);
const tempBathrooms = ref(0);
const tempMinPrice = ref(0);
const tempMaxPrice = ref(5000000);

// --- FUNGSI-FUNGSI FILTER ---
const toggleGuestDropdown = () => {
  isGuestDropdownOpen.value = !isGuestDropdownOpen.value;
};

const updateGuestCount = (type: 'adults' | 'children' | 'infants', increment: boolean) => {
  if (increment) {
    guests.value[type]++;
  } else if (guests.value[type] > (type === 'adults' ? 1 : 0)) { // Dewasa minimal 1
    guests.value[type]--;
  }
};

const totalGuests = computed(() => guests.value.adults + guests.value.children + guests.value.infants);

const openMoreFiltersModal = () => isMoreFiltersModalOpen.value = true;
const closeMoreFiltersModal = () => isMoreFiltersModalOpen.value = false;

const handleApplyFilters = () => {
  console.log('Advanced filters applied:', {
    bedrooms: tempBedrooms.value,
    beds: tempBeds.value,
    bathrooms: tempBathrooms.value,
    priceRange: [tempMinPrice.value, tempMaxPrice.value]
  });
  closeMoreFiltersModal();
  resetAndSearch();
};

const handleResetFilters = () => {
  tempBedrooms.value = 0;
  tempBeds.value = 0;
  tempBathrooms.value = 0;
  tempMinPrice.value = 0;
  tempMaxPrice.value = 5000000;
};

const handleSearch = () => {
  if (!selectedCity.value) {
    alert('Mohon pilih kota terlebih dahulu.');
    return;
  }
  resetAndSearch();
};

const resetAndSearch = () => {
  programs.value = []; // Clear existing programs
  currentPage.value = 1; // Reset to page 1
  hasMorePages.value = true; // Assume there are more pages
  loadMorePrograms(); // Load data from page 1 with current filters
};

interface Program {
  id: string;
  name: string;
  slug: string;
  description: string;
  address: string;
  image: string;
  category?: string;
  price?: string;
  bathrooms?: string;
  bedrooms?: string;
  location?: string;
  rating?: number;
  guestCapacity?: number;
}

const programs = ref<Program[]>([]);
const currentPage = ref(1);
const isLoading = ref(false);
const hasMorePages = ref(true);
const sentinel = ref<HTMLElement | null>(null);

const limitWords = (text: string, maxWords: number) => {
  if (!text) return '';
  const words = text.split(' ');
  if (words.length <= maxWords) return text;
  return words.slice(0, maxWords).join(' ') + '...';
};

// --- API HANDLING UNTUK KOTA DAN DISTRIK ---

// Fetch Cities
const fetchCities = async () => {
  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/location/cities?orderBy=id&order=asc&paginate=100&page=1', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
      },
    });
    const data = await response.json();
    if (data && data.data && Array.isArray(data.data.data)) {
      cities.value = data.data.data.map((item: any) => ({ id: item.id, name: item.name }));
      console.log('Cities loaded:', cities.value);
    } else {
      console.error('Format data kota tidak sesuai:', data);
      cities.value = [];
    }
  } catch (error) {
    console.error('Gagal memuat data kota:', error);
    cities.value = [];
  }
};

// Fetch Districts for a specific city ID
const fetchDistrictsByCityId = async (cityId: string) => {
  // Clear previous districts and selected district for the new city
  districts.value[cityId] = [];
  selectedDistrict.value = '';

  if (!cityId) return;

  try {
    const response = await fetch(`https://cms.bookaja.com/api/v1/location/regions/${cityId}?orderBy=id&order=asc&paginate=100&page=1`, {
        method: 'GET',
        headers: {
            'Content-Type': 'application/json',
        },
    });
    const data = await response.json();
    if (data && data.data && Array.isArray(data.data.data)) {
        districts.value[cityId] = data.data.data.map((item: any) => ({ id: item.id, name: item.name }));
        console.log(`Districts for city ID ${cityId} loaded:`, districts.value[cityId]);
    } else {
        console.error(`Format data distrik untuk city ID ${cityId} tidak sesuai:`, data);
        districts.value[cityId] = [];
    }
  } catch (error) {
    console.error(`Gagal memuat data distrik untuk city ID ${cityId}:`, error);
    districts.value[cityId] = [];
  }
};


// Watch for changes in selectedCity (which is now the city ID) to fetch districts
watch(selectedCity, (newCityId) => {
  if (newCityId) {
    fetchDistrictsByCityId(newCityId);
  } else {
    // If no city is selected, clear districts for all keys
    districts.value = {};
  }
});


// --- API HANDLING UNTUK PROGRAM/PROPERTI ---
const loadMorePrograms = async () => {
  if (isLoading.value || !hasMorePages.value) {
    console.log('Skipping load: isLoading or no more pages.');
    return;
  }

  isLoading.value = true;
  console.log(`Loading page: ${currentPage.value}`);
  try {
    const queryParams = new URLSearchParams();

    queryParams.append('orderBy', 'is_featured');
    queryParams.append('order', 'desc');
    queryParams.append('paginate', '10');
    queryParams.append('page', currentPage.value.toString());

    // --- MENAMBAHKAN PARAMETER FILTER BARU SESUAI FORMAT URL YANG DIMINTA ---

    // Tags
    selectedTags.value.forEach((tagId, index) => {
      queryParams.append(`tags[${index}]`, tagId);
    });

    // Amenities (Jika 'armenities' adalah typo, gunakan 'amenities')
    // Jika API Anda memang menggunakan 'armenities', ganti kembali ke `armenities[${index}]`
    selectedAmenities.value.forEach((amenityId, index) => {
      queryParams.append(`amenities[${index}]`, amenityId);
    });

    // Facilities
    selectedFacilities.value.forEach((facilityId, index) => {
      queryParams.append(`facilities[${index}]`, facilityId);
    });

    // Building Type
    if (selectedBuildingType.value) {
      queryParams.append('building_type', selectedBuildingType.value);
    }

    // Cities (menggunakan ID kota yang dipilih, dalam format array seperti contoh)
    // Karena `selectedCity` adalah single value, kita akan mengirimkannya sebagai `cities[0]`
    if (selectedCity.value) {
      queryParams.append('cities[0]', selectedCity.value);
    }

    // Regions (menggunakan ID distrik/region yang dipilih, dalam format array seperti contoh)
    // Karena `selectedDistrict` adalah single value, kita akan mengirimkannya sebagai `regions[0]`
    if (selectedDistrict.value) {
      queryParams.append('regions[0]', selectedDistrict.value);
    }


    // --- FILTER YANG SUDAH ADA (sebelumnya sudah disesuaikan untuk ID) ---
    if (checkinDate.value) {
      queryParams.append('checkin', checkinDate.value);
    }
    if (checkoutDate.value) {
      queryParams.append('checkout', checkoutDate.value);
    }
    if (guests.value.adults > 0) {
      queryParams.append('adults', guests.value.adults.toString());
    }
    // Tambahkan filter tamu lain jika API mendukungnya:
    // if (guests.value.children > 0) { queryParams.append('children', guests.value.children.toString()); }
    // if (guests.value.infants > 0) { queryParams.append('infants', guests.value.infants.toString()); }

    if (tempBedrooms.value > 0) {
      queryParams.append('bedrooms', tempBedrooms.value.toString());
    }
    if (tempBeds.value > 0) {
      queryParams.append('beds', tempBeds.value.toString());
    }
    if (tempBathrooms.value > 0) {
      queryParams.append('bathrooms', tempBathrooms.value.toString());
    }
    if (tempMinPrice.value > 0) {
      queryParams.append('minPrice', tempMinPrice.value.toString());
    }
    if (tempMaxPrice.value < 5000000) { // Asumsi 5M adalah batas default max
      queryParams.append('maxPrice', tempMaxPrice.value.toString());
    }

    const url = `https://cms.bookaja.com/api/v1/building?${queryParams.toString()}`;
    console.log(url)

    const response = await fetch(url, {
      method: "GET",
      headers: {
        "Content-Type": "application/json",
      },
    });
    const data = await response.json();

    if (data && data.data && Array.isArray(data.data.data)) {
      const newPrograms = data.data.data.map((item: any, index: number) => {
        const media = Array.isArray(item.room?.media) ? item.room.media[0]?.original_url : '/images/program-01.jpg';
        return ({
          id: item.id,
          name: item.name,
          slug: item.slug,
          description: item.description,
          address: item.address,
          image: media,
          category: item.category_name || ['Website', 'Mobile', 'UI/UX Design', 'Kelas'][index % 4],
          price: item.room?.daily_rate || (Math.floor(Math.random() * 20) + 1) * 1000000 + 500000,
          bedrooms: item.room?.beedroom,
          bathrooms: item.room?.bathroom,
          location: item.location || `Tabanan, Bali`,
          rating: item.rating || parseFloat((Math.random() * (5.0 - 4.0) + 4.0).toFixed(1)),
          guestCapacity: item.room?.capacity || Math.floor(Math.random() * 5) + 1,
        })
      });

      programs.value = [...programs.value, ...newPrograms];

      if (data.data.next_page_url) {
        currentPage.value++;
      } else {
        hasMorePages.value = false;
      }
      console.log(`Loaded ${newPrograms.length} items. Total: ${programs.value.length}. Next page: ${currentPage.value}. Has more pages: ${hasMorePages.value}`);

    } else {
      console.error("Format data tidak sesuai:", data);
      hasMorePages.value = false;
    }
  } catch (error) {
    console.error("Gagal memuat data program:", error);
    hasMorePages.value = false;
  } finally {
    isLoading.value = false;
  }
};

// --- INTERSECTION OBSERVER ---
let observer: IntersectionObserver;

onMounted(() => {
  // Muat data awal (page 1) untuk programs
  loadMorePrograms();
  // Muat data kota saat komponen di-mount
  fetchCities();

  // Setup Observer untuk infinite scroll programs
  observer = new IntersectionObserver(([entry]) => {
    if (entry && entry.isIntersecting && hasMorePages.value) {
      loadMorePrograms();
    }
  }, {
    rootMargin: '0px 0px 200px 0px',
  });

  if (sentinel.value) {
    observer.observe(sentinel.value);
  }
});

onUnmounted(() => {
  if (observer) {
    observer.disconnect();
  }
});

const filteredPrograms = computed(() => {
  return programs.value;
});

const goToProgram = (slug: string) => {
  router.push(`/search/${slug}`);
};
</script>

<style>
  /* ... styling lama ... */
  /* Styling untuk input range slider */
  input[type=range] {
    -webkit-appearance: none;
    appearance: none;
    width: 100%;
    height: 8px;
    background: #ddd;
    border-radius: 5px;
    outline: none;
    opacity: 0.7;
    transition: opacity .2s;
  }

  input[type=range]:hover {
    opacity: 1;
  }

  input[type=range]::-webkit-slider-thumb {
    -webkit-appearance: none;
    appearance: none;
    width: 20px;
    height: 20px;
    background: #0151CA;
    cursor: pointer;
    border-radius: 50%;
  }

  input[type=range]::-moz-range-thumb {
    width: 20px;
    height: 20px;
    background: #0151CA;
    cursor: pointer;
    border-radius: 50%;
  }
</style>
<template>
  <div v-if="isMoreFiltersModalOpen" class="fixed inset-0 z-50 bg-black bg-opacity-60 flex items-center justify-center p-4 transition-opacity duration-300" @click.self="closeMoreFiltersModal">
    <div class="bg-white rounded-xl shadow-2xl max-w-2xl w-full max-h-[90vh] flex flex-col">
      <div class="p-4 border-b flex justify-between items-center flex-shrink-0">
        <h3 class="text-lg font-semibold text-gray-800">Filter Tambahan</h3>
        <button @click="closeMoreFiltersModal" class="p-1 rounded-full text-gray-400 hover:bg-gray-100 hover:text-gray-700">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="p-6 space-y-6 overflow-y-auto">
        <div>
          <h4 class="font-semibold text-gray-700 mb-3">Spesifikasi Ruangan</h4>
          <div class="flex items-center justify-between py-2">
            <span>Bedrooms</span>
            <div class="flex items-center gap-4">
              <button @click="tempBedrooms > 0 && tempBedrooms--" class="w-8 h-8 border rounded-full text-lg font-bold flex items-center justify-center hover:bg-gray-50 active:bg-gray-100">-</button>
              <span class="w-8 text-center font-medium text-lg">{{ tempBedrooms }}</span>
              <button @click="tempBedrooms++" class="w-8 h-8 border rounded-full text-lg font-bold flex items-center justify-center hover:bg-gray-50 active:bg-gray-100">+</button>
            </div>
          </div>
          <div class="flex items-center justify-between py-2">
            <span>Beds</span>
            <div class="flex items-center gap-4">
              <button @click="tempBeds > 0 && tempBeds--" class="w-8 h-8 border rounded-full text-lg font-bold flex items-center justify-center hover:bg-gray-50 active:bg-gray-100">-</button>
              <span class="w-8 text-center font-medium text-lg">{{ tempBeds }}</span>
              <button @click="tempBeds++" class="w-8 h-8 border rounded-full text-lg font-bold flex items-center justify-center hover:bg-gray-50 active:bg-gray-100">+</button>
            </div>
          </div>
          <div class="flex items-center justify-between py-2">
            <span>Bathrooms</span>
            <div class="flex items-center gap-4">
              <button @click="tempBathrooms > 0 && tempBathrooms--" class="w-8 h-8 border rounded-full text-lg font-bold flex items-center justify-center hover:bg-gray-50 active:bg-gray-100">-</button>
              <span class="w-8 text-center font-medium text-lg">{{ tempBathrooms }}</span>
              <button @click="tempBathrooms++" class="w-8 h-8 border rounded-full text-lg font-bold flex items-center justify-center hover:bg-gray-50 active:bg-gray-100">+</button>
            </div>
          </div>
        </div>
        <div class="border-t pt-6">
          <h4 class="font-semibold text-gray-700 mb-3">Rentang Harga (per malam)</h4>
          <div class="flex items-center gap-4">
            <div class="w-1/2">
              <label class="text-sm">Min: IDR {{ new Intl.NumberFormat('id-ID').format(tempMinPrice) }}</label>
              <input type="range" v-model.number="tempMinPrice" min="0" max="4900000" step="100000">
            </div>
            <div class="w-1/2">
              <label class="text-sm">Max: IDR {{ new Intl.NumberFormat('id-ID').format(tempMaxPrice) }}</label>
              <input type="range" v-model.number="tempMaxPrice" min="100000" max="5000000" step="100000">
            </div>
          </div>
        </div>
      </div>
      <div class="p-4 border-t flex justify-between items-center flex-shrink-0">
        <button @click="handleResetFilters" class="font-semibold underline text-gray-700 hover:text-black">Reset</button>
        <button @click="handleApplyFilters" class="px-6 py-2 bg-[#0151CA] hover:bg-opacity-90 text-white rounded-lg font-semibold">Apply Filters</button>
      </div>
    </div>
  </div>
  <section class="py-8" id="profile">
    <AtomsContainer>
      <div class="p-4 mb-8 bg-white rounded-xl shadow-md">
        <div class="flex items-end gap-4">
          <div style="flex-basis: 20%;">
            <label class="text-sm font-semibold mb-1 block">Kota</label>
            <select v-model="selectedCity" class="w-full px-3 py-2 border rounded-md">
              <option disabled value="">Pilih Kota</option>
              <option v-for="city in cities" :key="city.id" :value="city.id">{{ city.name }}</option>
            </select>
          </div>
          <div style="flex-basis: 20%;">
            <label class="text-sm font-semibold mb-1 block">Distrik</label>
            <select v-model="selectedDistrict" :disabled="!selectedCity || !districts[selectedCity] || districts[selectedCity].length === 0" class="w-full px-3 py-2 border rounded-md">
              <option disabled value="">Pilih Distrik</option>
              <option v-for="district in districts[selectedCity]" :key="district.id" :value="district.id">{{ district.name }}</option>
            </select>
          </div>
          <div style="flex-basis: 25%;">
            <label class="text-sm font-semibold mb-1 block">Check-in & Check-out</label>
            <div class="flex items-center w-full border rounded-md overflow-hidden">
              <input type="date" v-model="checkinDate" class="w-1/2 px-3 py-2 border-r outline-none focus:ring-1 focus:ring-orange-500" placeholder="Check-in">
              <input type="date" v-model="checkoutDate" class="w-1/2 px-3 py-2 outline-none focus:ring-1 focus:ring-orange-500" placeholder="Check-out">
            </div>
          </div>
          <div class="relative" style="flex-basis: 15%;">
            <label for="guests" class="block text-sm font-semibold text-gray-700 mb-1">Guest</label>
            <button @click="toggleGuestDropdown" class="w-full bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 p-2.5 flex justify-between items-center">
              <span>{{ totalGuests }} Guest{{ totalGuests > 1 ? 's' : ''}}</span>
              <svg class="w-4 h-4 transform transition-transform" :class="{'rotate-180': isGuestDropdownOpen}" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path>
              </svg>
            </button>
            <div v-if="isGuestDropdownOpen" class="absolute mt-1 w-full bg-white border border-gray-300 rounded-lg shadow-lg z-20 p-3 space-y-2">
              <div class="flex justify-between items-center">
                <span class="text-sm text-gray-700">Adults</span>
                <div class="flex items-center space-x-2">
                  <button @click="updateGuestCount('adults', false)" class="px-2 py-0.5 border rounded hover:bg-gray-100">-</button>
                  <span>{{ guests.adults }}</span>
                  <button @click="updateGuestCount('adults', true)" class="px-2 py-0.5 border rounded hover:bg-gray-100">+</button>
                </div>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-sm text-gray-700">Children</span>
                <div class="flex items-center space-x-2">
                  <button @click="updateGuestCount('children', false)" class="px-2 py-0.5 border rounded hover:bg-gray-100">-</button>
                  <span>{{ guests.children }}</span>
                  <button @click="updateGuestCount('children', true)" class="px-2 py-0.5 border rounded hover:bg-gray-100">+</button>
                </div>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-sm text-gray-700">Infants</span>
                <div class="flex items-center space-x-2">
                  <button @click="updateGuestCount('infants', false)" class="px-2 py-0.5 border rounded hover:bg-gray-100">-</button>
                  <span>{{ guests.infants }}</span>
                  <button @click="updateGuestCount('infants', true)" class="px-2 py-0.5 border rounded hover:bg-gray-100">+</button>
                </div>
              </div>
            </div>
          </div>
          <div style="flex-basis: 10%;">
            <button @click="openMoreFiltersModal" class="w-full h-full min-h-[42px] px-3 py-2 border rounded-md font-semibold hover:bg-gray-50 transition-colors"> + Filter </button>
          </div>
          <div class="flex-grow">
            <button @click="handleSearch" class="w-full h-full min-h-[42px] px-4 py-2 bg-[#0E2B4E] text-white rounded-md font-bold hover:bg-orange-600 transition-colors"> Search </button>
          </div>
        </div>
      </div>
      <div class="">
        <div v-if="filteredPrograms.length > 0" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6">
          <div
            v-for="program in filteredPrograms"
            :key="program.id"
            class="bg-white p-4 rounded-xl shadow-lg transform transition duration-300 ease-in-out hover:scale-105 flex flex-col justify-between"
          >
            <div>
              <img
                :src="program.image"
                :alt="program.name"
                class="object-cover rounded-xl w-full h-48 opacity-0 animate-fade-in mt-2"
                @load="event => (event.target as HTMLImageElement).style.opacity = '1'" 
              />
              <h3 @click="goToProgram(program.slug)" class="mt-4 text-[#0E2B4E] dark:text-[#0E2B4E] text-xl font-semibold truncate" :title="program.name" style="cursor: pointer;">
                {{ program.name }}
              </h3>
              <h3 class="mt-4 text-[#0E2B4E] dark:text-[#0E2B4E] text-lg font-semibold truncate" :title="program.name">
                {{ program.address }}
              </h3>
              <h4 class="mt-1 text-[#0E2B4E] dark:text-[#0E2B4E] text-md" :title="program.name">
                {{ program.guestCapacity }} guest | {{ program.bedrooms }} bedrooms | {{ program.bathrooms }} bathrooms 
              </h4>
              <h3 class="mt-4 text-[#0E2B4E] dark:text-[#0E2B4E] text-xl font-semibold truncate" :title="program.name">
                IDR {{ new Intl.NumberFormat('id-ID').format(typeof program.price === 'string' ? parseFloat(program.price) : program.price || 0) }} / malam
              </h3>
            </div>
          </div>
        </div>
        <div v-else-if="!isLoading" class="text-center py-10 text-gray-500 dark:text-gray-400">
          <p class="text-xl">Tidak ada produk yang ditemukan.</p>
        </div>

        <div ref="sentinel" class="h-10 text-center py-8">
          <p v-if="isLoading" class="text-gray-500">Memuat lebih banyak produk...</p>
          <p v-if="!hasMorePages && !isLoading && filteredPrograms.length > 0" class="text-gray-400">Anda telah melihat semua produk.</p>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>