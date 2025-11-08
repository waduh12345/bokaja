<script setup lang="ts">
import { Swiper, SwiperSlide } from "swiper/vue";
import { Autoplay, Pagination, Navigation } from "swiper/modules";
import { ref } from "vue";

import "swiper/css";
import "swiper/css/navigation";
import "swiper/css/pagination";
import "swiper/css/autoplay";

const router = useRouter(); // Inisialisasi router

// Definisikan tipe untuk item slider agar lebih jelas
interface SliderItem {
  id: number;
  image: string;
  image_mobile: string;
  title?: string;
  description?: string;
  subtitle?: string; // Ditambahkan untuk contoh subtitle di template
}

const slider = ref<SliderItem[]>([]);
const url = "https://cms-katering.karuhundeveloper.com/api/slider";

// --- State untuk card filter ---
const isDestinationDropdownOpen = ref(false);
const selectedDestination = ref("All Destination");
const destinations = ref(["Jakarta", "Bali", "Bandung", "Surabaya", "Yogyakarta"]); // Contoh destinasi

const isGuestDropdownOpen = ref(false);
const guests = ref({
  adults: 1,
  children: 0,
  infants: 0,
});

// --- Fungsi untuk card filter ---
const toggleDestinationDropdown = () => {
  isDestinationDropdownOpen.value = !isDestinationDropdownOpen.value;
};

const selectDestination = (destination: string) => {
  selectedDestination.value = destination;
  isDestinationDropdownOpen.value = false;
};

const toggleGuestDropdown = () => {
  isGuestDropdownOpen.value = !isGuestDropdownOpen.value;
};

const updateGuestCount = (type: 'adults' | 'children' | 'infants', increment: boolean) => {
  if (increment) {
    guests.value[type]++;
  } else if (guests.value[type] > (type === 'adults' ? 1 : 0) ) { // Dewasa minimal 1
    guests.value[type]--;
  }
};

const totalGuests = computed(() => guests.value.adults + guests.value.children + guests.value.infants);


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
      title: item.title || `Judul Slide ${item.id}`,
      description:
        item.description || `Deskripsi singkat untuk slide ${item.id}.`,
      subtitle: item.subtitle, // Pastikan API mengirimkan ini atau beri fallback
    }));
  } else {
    console.error(
      "Format data tidak sesuai atau data tidak ditemukan:",
      result
    );
    slider.value = [
      {
        id: 1,
        image:
          "https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1920&h=1080&q=80",
        image_mobile:
          "https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=800&h=1200&q=80",
        title: "Apartemen Nyaman di Pusat Kota",
        description: "Nikmati kemewahan dan kenyamanan tinggal di apartemen modern kami.",
        subtitle: "Dengan Fasilitas Lengkap"
      },
      {
        id: 2,
        image:
          "https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1920&h=1080&q=80",
        image_mobile:
          "https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=800&h=1200&q=80",
        title: "Villa Eksklusif dengan Pemandangan Terbaik",
        description: "Relaksasi sempurna menanti Anda di villa pribadi kami yang menawan.",
        subtitle: "Kolam Renang Pribadi"
      },
    ];
  }
} catch (error) {
  console.error("Gagal mengambil data slider:", error);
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

try {
  const citiesUrl = "https://cms.bookaja.com/api/v1/location/cities?orderBy=id&order=asc&paginate=10&page=1";
  const citiesResponse = await fetch(citiesUrl, {
    method: "GET",
    headers: {
      "Content-Type": "application/json",
    },
  });

  if (!citiesResponse.ok) {
    throw new Error(`HTTP error! status: ${citiesResponse.status}`);
  }

  const citiesResult = await citiesResponse.json();

  // Pastikan format respons API sesuai dan ekstrak nama kota
  if (citiesResult && Array.isArray(citiesResult.data.data)) {
    const cityNames = citiesResult.data.data.map((city: any) => city.name);
    // Gabungkan "All Destination" dengan daftar kota dari API
    destinations.value = ["All Destination", ...cityNames];
  } else {
    console.error("Format data kota tidak sesuai:", citiesResult);
    // Fallback jika API gagal, 'destinations' akan tetap berisi ["All Destination"]
  }
} catch (error) {
  console.error("Gagal mengambil data kota:", error);
  // Fallback jika fetch gagal
}


// State untuk filter (sebagian mungkin sudah Anda miliki)
const checkinDate = ref('');
const checkoutDate = ref('');



const handleSearch = () => {
  // 1. Buat objek untuk menampung parameter query
  const queryParams: Record<string, any> = {};

  // 2. Isi objek hanya dengan filter yang memiliki nilai
  if (selectedDestination.value && selectedDestination.value !== 'All Destination') {
    queryParams.city = selectedDestination.value;
  }
  if (checkinDate.value) {
    queryParams.checkin = checkinDate.value;
  }
  if (checkoutDate.value) {
    queryParams.checkout = checkoutDate.value;
  }
  if (guests.value.adults > 0) {
    queryParams.adults = guests.value.adults;
  }
  if (guests.value.children > 0) {
    queryParams.children = guests.value.children;
  }
  if (guests.value.infants > 0) {
    queryParams.infants = guests.value.infants;
  }

  // 3. Gunakan router untuk navigasi ke halaman search dengan query yang sudah dibuat
  router.push({
    path: '/search',
    query: queryParams
  });
};
</script>

<template>
  <section class="relative w-full min-h-screen h-screen overflow-hidden flex flex-col items-center justify-center p-4">
    <video
      src="/slider.mp4"
      class="absolute top-0 left-0 w-full h-full object-cover"
      autoplay
      loop
      muted
      playsinline
    ></video>

    <div class="absolute inset-0 bg-black bg-opacity-40"></div> 

    <div class="relative z-10 text-center text-white mb-10 mt-40"> <h3 class="text-4xl md:text-5xl font-bold leading-tight drop-shadow-lg">Redefining your stay</h3>
        <h5 class="text-lg md:text-xl mt-3 drop-shadow-lg max-w-2xl mx-auto">From urban apartments to serene villas, where hotel quality meets the comfort of home.</h5>
    </div>

    <div class="relative z-10 w-11/12 md:w-3/4 lg:w-3/3"> 
        <div class="bg-white shadow-2xl rounded-2xl p-4 md:p-6">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-5 gap-4 items-end">
                <div class="relative">
                    <label for="destination" class="block text-sm font-medium text-gray-700 mb-1">All Destination</label>
                    <button
                      @click="toggleDestinationDropdown"
                      class="w-full bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 p-2.5 flex justify-between items-center"
                    >
                      <span>{{ selectedDestination }}</span>
                      <svg class="w-4 h-4 transform transition-transform" :class="{'rotate-180': isDestinationDropdownOpen}" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
                    </button>
                    <div v-if="isDestinationDropdownOpen" class="absolute mt-1 w-full bg-white border border-gray-300 rounded-lg shadow-lg z-20 max-h-48 overflow-y-auto">
                      <a
                        v-for="dest in destinations"
                        :key="dest"
                        href="#"
                        @click.prevent="selectDestination(dest)"
                        class="block px-4 py-2 text-sm text-gray-700 hover:bg-gray-100"
                      >{{ dest }}</a>
                    </div>
                </div>

                <div>
                    <label for="checkin" class="block text-sm font-medium text-gray-700 mb-1">Check In</label>
                    <input type="date" id="checkin" name="checkin" class="w-full bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 p-2.5" />
                </div>

                <div>
                    <label for="checkout" class="block text-sm font-medium text-gray-700 mb-1">Check Out</label>
                    <input type="date" id="checkout" name="checkout" class="w-full bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 p-2.5" />
                </div>
                
                <div class="relative">
                    <label for="guests" class="block text-sm font-medium text-gray-700 mb-1">Guest</label>
                    <button
                      @click="toggleGuestDropdown"
                      class="w-full bg-gray-50 border border-gray-300 text-gray-900 text-sm rounded-lg focus:ring-orange-500 focus:border-orange-500 p-2.5 flex justify-between items-center"
                    >
                      <span>{{ totalGuests }} Guest{{ totalGuests > 1 ? 's' : ''}}</span>
                      <svg class="w-4 h-4 transform transition-transform" :class="{'rotate-180': isGuestDropdownOpen}" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7"></path></svg>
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

                <div class="md:col-span-2 lg:col-span-1">
                    <button @click="handleSearch" class="w-full bg-[#0E2B4E] text-white font-semibold py-2.5 px-4 rounded-lg focus:outline-none focus:ring-2 focus:ring-orange-300 mt-5 lg:mt-0">
                      Search
                    </button>
                </div>
            </div>
        </div>
    </div>
</section>
</template>

<style scoped>
/* Styling untuk Swiper Pagination agar lebih terlihat di berbagai background */
:deep(.swiper-pagination-bullet) {
  background-color: rgba(255, 255, 255, 0.7);
  opacity: 1;
  width: 10px;
  height: 10px;
  transition: background-color 0.3s ease, width 0.3s ease; /* Tambahkan transisi untuk lebar */
}

:deep(.swiper-pagination-bullet-active) {
  background-color: #ffffff;
  width: 25px; /* Lebar lebih besar untuk bullet aktif */
  border-radius: 5px; /* Sesuaikan radius jika ingin bentuk kapsul */
}

/* Styling untuk Swiper Navigation Buttons agar lebih terlihat */
:deep(.swiper-button-prev),
:deep(.swiper-button-next) {
  color: #ffffff; /* Warna ikon panah */
  background-color: rgba(0, 0, 0, 0.2); /* Latar belakang semi-transparan lebih soft */
  width: 44px; /* Lebar tombol */
  height: 44px; /* Tinggi tombol */
  border-radius: 50%; /* Membuat tombol menjadi lingkaran */
  transition: background-color 0.3s ease;
  box-shadow: 0 2px 5px rgba(0,0,0,0.1); /* Shadow halus */
}

:deep(.swiper-button-prev::after),
:deep(.swiper-button-next::after) {
  font-size: 20px; /* Ukuran ikon panah */
  font-weight: bold;
}

:deep(.swiper-button-prev:hover),
:deep(.swiper-button-next:hover) {
  background-color: rgba(0, 0, 0, 0.4); /* Latar belakang saat hover */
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
  z-index: 0; /* Swiper di belakang card */
}

/* Additional styling for inputs to match common design patterns */
input[type="date"]::-webkit-calendar-picker-indicator {
    cursor: pointer;
    opacity: 0.7;
}
input[type="date"]:hover::-webkit-calendar-picker-indicator {
    opacity: 1;
}
</style>