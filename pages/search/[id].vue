<script setup lang="ts">
  import {
    useRoute,
    useRouter
  } from 'vue-router';
  import {
    ref,
    onMounted,
    onUnmounted,
    computed,
    watch
  } from 'vue'; // onUnmounted ditambahkan
  import {
    useHead
  } from '#app';
  import {
    Swiper,
    SwiperSlide
  } from 'swiper/vue'; // Import Swiper
  import {
    Autoplay,
    Pagination,
    Navigation
  } from 'swiper/modules'; // Import modul Swiper
  // ... (kode dari interface Product hingga useRouter) ...
  const router = useRouter();
  const selectedRoomId = ref('');
  const existingToken = ref < string | null > (null); // Gunakan ref untuk reaktivitas
  const building_id = ref < string | null > (null); // Gunakan ref untuk reaktivitas
  // --- STATE BARU UNTUK SLIDER BANNER ATAS ---
  
  const swiperModules = [Autoplay, Pagination, Navigation];
  // Interface untuk struktur data produk yang lebih detail
  interface MediaItem {
    id: number | string; // ID bisa string untuk dummy
    original_url: string;
  }
  interface ProductCategory {
    id: number;
    name: string;
  }
  interface Product {
    id: string;
    title: string;
    apiImages: MediaItem[]; // Gambar asli dari API
    content: string;
    address: string;
    rooms: string;
    facilities: string;
    armenities: string;
    tags: string;
    date: string; // Tanggal publikasi
    category ? : ProductCategory;
    price ? : number;
    formattedPrice ? : string; // Harga yang sudah diformat
    rating ? : number; // Tambahan: Rating produk (misal 4.5)
    reviewCount ? : number; // Tambahan: Jumlah penilaian
    soldCount ? : number; // Tambahan: Jumlah terjual
    location ? : string;
    guestCapacity ? : string;
    bedrooms ? : string;
    bathrooms ? : string;
    // Tambahkan field lain jika ada dari API, misal: stock, SKU, dll.
  }
  const route = useRoute();
  const product = ref < Product | null > (null);
  const isLoading = ref(true);
  const selectedImageIndex = ref(0);
  const isFavorited = ref(false); // State untuk tombol favorit
  // Data dummy untuk thumbnail
  const dummyThumbnailImages = ref < MediaItem[] > ([{
    id: 'dummy-1',
    original_url: 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/06/e4/ab/5b/sorido-bay-resort.jpg?w=1000&h=-1&s=1'
  }, {
    id: 'dummy-2',
    original_url: 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/06/e4/ab/5b/sorido-bay-resort.jpg?w=1000&h=-1&s=1'
  }, {
    id: 'dummy-3',
    original_url: 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/06/e4/ab/5b/sorido-bay-resort.jpg?w=1000&h=-1&s=1'
  }, {
    id: 'dummy-4',
    original_url: 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/06/e4/ab/5b/sorido-bay-resort.jpg?w=1000&h=-1&s=1'
  }, {
    id: 'dummy-5',
    original_url: 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/06/e4/ab/5b/sorido-bay-resort.jpg?w=1000&h=-1&s=1'
  }, ]);
  // --- Fungsi goCheckout yang Diperbaiki ---
  const goCheckout = async () => {
    if (!existingToken.value) {
      alert('Anda perlu login untuk melanjutkan checkout.');
      router.push('/sign-in');
      return; // Hentikan eksekusi jika tidak ada token
    }
    if (!selectedRoomId.value) {
      alert('Mohon pilih ruangan terlebih dahulu.');
      return;
    }
    if (!checkinDate.value || !checkoutDate.value) {
      alert('Mohon lengkapi tanggal Checkin dan Checkout.');
      return;
    }
    if (totalGuests.value === 0) {
      alert('Jumlah tamu tidak boleh kosong.');
      return;
    }
    if (new Date(checkinDate.value) >= new Date(checkoutDate.value)) {
      alert('Tanggal Checkin harus sebelum Tanggal Checkout.');
      return;
    }
    try {
      const response = await fetch('https://cms.bookaja.com/api/v1/transaction', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json',
          'Authorization': `Bearer ${existingToken.value}`
        },
        body: JSON.stringify({
          data: [{
            building_id: Number(building_id.value), // Pastikan ini number
            building_room_id: Number(selectedRoomId.value), // Pastikan ini number
            check_in: checkinDate.value,
            check_out: checkoutDate.value,
            guest: totalGuests.value,
          }]
        }),
      });
      if (response.ok) { // Asumsi useApi mengembalikan respons fetch asli atau objek dengan properti 'ok'
        const result = await response.json(); // Jika API mengembalikan JSON
        console.log('Transaksi berhasil:', result);
        // Redirect ke halaman checkout atau halaman sukses
        window.open(result.data.payment_link, '_blank');
      } else {
        const errorData = await response.json(); // Coba parse error response
        console.error('Gagal melakukan transaksi:', response.status, errorData);
        alert(`Gagal melakukan transaksi: ${errorData.message || 'Terjadi kesalahan.'}`);
      }
    } catch (error) {
      console.error('Terjadi kesalahan saat mengirim transaksi:', error);
      alert('Terjadi kesalahan jaringan atau server.');
    }
  };
  const mainImageUrl = computed(() => {
    return dummyThumbnailImages.value[selectedImageIndex.value]?.original_url || 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/06/e4/ab/5b/sorido-bay-resort.jpg?w=1000&h=-1&s=1';
  });
  const thumbnailSliderImages = computed(() => {
    return dummyThumbnailImages.value;
  });

  function selectImage(index: number) {
    if (index < dummyThumbnailImages.value.length) {
      selectedImageIndex.value = index;
    }
  }

  const formatCurrency = (value: number) => {
    return new Intl.NumberFormat('id-ID', {
      style: 'currency',
      currency: 'IDR',
      minimumFractionDigits: 0,
    }).format(value);
  };
    const fetchProduk = async (id: string | string[]) => {
  isLoading.value = true;
  product.value = null;
  selectedImageIndex.value = 0;
  try {
    const response = await fetch(`https://cms.bookaja.com/api/v1/building/${id}`);
    if (!response.ok) {
      product.value = null;
      isLoading.value = false;
      console.error(`Error fetching product: ${response.status}`);
      return;
    }
    const data = await response.json();
    if (data && data.data) {
      const apiProduct = data.data;

      // Transform the media array for the slider
      const transformedImages = apiProduct.media.map((image: any) => ({
        id: image.id,
        url: image.original_url,
        alt: apiProduct.name || 'Product Image', // Use product name as alt text, or a default
      }));

      building_id.value = apiProduct.id;
      product.value = {
        id: apiProduct.id,
        title: apiProduct.name,
        apiImages: apiProduct.media || [], // Keep this if you use it elsewhere
        content: apiProduct.description || 'Deskripsi tidak tersedia.',
        address: apiProduct.address || 'Deskripsi tidak tersedia.',
        date: apiProduct.created_at ? new Date(apiProduct.created_at).toLocaleDateString("id-ID", {
          day: "numeric",
          month: "long",
          year: "numeric",
        }) : "-",
        category: apiProduct.building_type ? apiProduct.building_type.name : 'N/A', // Assuming category is building_type.name
        price: apiProduct.price, // Your API response doesn't show a 'price' directly in the main building object, you might need to adjust this based on where price is
        facilities: apiProduct.facilities || [],
        tags: apiProduct.tags || [],
        armenities: apiProduct.armenities || [],
        rooms: apiProduct.rooms || [],
        formattedPrice: apiProduct.price ? formatCurrency(apiProduct.price) : 'Hubungi Kami', // This still relies on apiProduct.price
        rating: apiProduct.rating || 4.8, // Contoh
        reviewCount: apiProduct.review_count || 72, // Contoh
        soldCount: apiProduct.sold_count || 150, // Contoh
      };

      // Assign the transformed images to bannerSliderImages
      bannerSliderImages.value = transformedImages;

    } else {
      product.value = null;
      bannerSliderImages.value = []; // Clear images if no product data
    }
  } catch (error) {
    console.error("Gagal memuat data produk:", error);
    product.value = null;
    bannerSliderImages.value = []; // Clear images on error
  } finally {
    isLoading.value = false;
  }
};

// Make sure bannerSliderImages is declared as a ref
const bannerSliderImages = ref([]);
  const limitWords = (text: string, maxWords: number) => {
    if (!text) return "";
    const words = text.split(" ");
    if (words.length <= maxWords) return text;
    return words.slice(0, maxWords).join(" ") + "...";
  };
  onMounted(() => {
    if (typeof window !== 'undefined') { // Pastikan hanya dijalankan di client-side
      existingToken.value = localStorage.getItem('authToken');
    }
    const productId = route.params.id;
    if (productId) {
      fetchProduk(productId);
    } else {
      console.error("ID Produk tidak ditemukan di route.");
      isLoading.value = false;
    }
  });
  const checkinDate = ref('');
  const checkoutDate = ref('');
  const guests = ref({
    adults: 1,
    children: 0,
    infants: 0
  });
  // State untuk UI Filter
  const isGuestDropdownOpen = ref(false);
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
  const thumbnailScrollContainer = ref < HTMLElement | null > (null);
  const canScrollLeft = ref(false);
  const canScrollRight = ref(false);
  const checkScrollability = () => {
    if (thumbnailScrollContainer.value) {
      canScrollLeft.value = thumbnailScrollContainer.value.scrollLeft > 5;
      canScrollRight.value = thumbnailScrollContainer.value.scrollLeft < (thumbnailScrollContainer.value.scrollWidth - thumbnailScrollContainer.value.clientWidth - 5);
    }
  };
  const scrollThumbnails = (direction: 'left' | 'right') => {
    if (thumbnailScrollContainer.value) {
      const scrollAmount = thumbnailScrollContainer.value.clientWidth * 0.75;
      thumbnailScrollContainer.value.scrollBy({
        left: direction === 'left' ? -scrollAmount : scrollAmount,
        behavior: 'smooth',
      });
      setTimeout(checkScrollability, 350);
    }
  };
  onMounted(() => {
    if (thumbnailScrollContainer.value) {
      thumbnailScrollContainer.value.addEventListener('scroll', checkScrollability);
    }
    watch(thumbnailSliderImages, () => {
      setTimeout(checkScrollability, 150);
    }, {
      immediate: true,
      deep: true
    });
  });
  onUnmounted(() => {
    if (thumbnailScrollContainer.value) {
      thumbnailScrollContainer.value.removeEventListener('scroll', checkScrollability);
    }
  });
  const toggleFavorite = () => {
    isFavorited.value = !isFavorited.value;
    // Tambahkan logika untuk menyimpan status favorit ke backend/localStorage
    console.log("Status favorit:", isFavorited.value);
  };
  const shareOnSocialMedia = (platform: 'facebook' | 'twitter' | 'whatsapp') => {
    if (!product.value) return;
    const pageUrl = `https://katering.karuhundeveloper.com/produk/${product.value.id}`;
    const text = `Lihat produk menarik ini: ${product.value.title}`;
    let shareUrl = '';
    switch (platform) {
      case 'facebook':
        shareUrl = `https://www.facebook.com/sharer/sharer.php?u=${encodeURIComponent(pageUrl)}`;
        break;
      case 'twitter':
        shareUrl = `https://twitter.com/intent/tweet?url=${encodeURIComponent(pageUrl)}&text=${encodeURIComponent(text)}`;
        break;
      case 'whatsapp':
        shareUrl = `https://api.whatsapp.com/send?text=${encodeURIComponent(text + ' ' + pageUrl)}`;
        break;
    }
    if (shareUrl) {
      window.open(shareUrl, '_blank', 'noopener,noreferrer');
    }
  };
  // Placeholder untuk fungsi add to cart dan beli sekarang
  const addToCart = () => {
    if (!product.value) return;
    console.log(`Produk ${product.value.title} ditambahkan ke keranjang.`);
    // Implementasi logika add to cart
  };
  const buyNow = () => {
    if (!product.value) return;
    console.log(`Membeli produk ${product.value.title} sekarang.`);
  };
  const standards = ref([{
    // Ikon Wi-Fi
    icon: `data:image/svg+xml,%3csvg
			xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' class='w-8 h-8'%3e%3cpath fill-rule='evenodd' d='M12.98 2.52a1.23 1.23 0 0 0-1.96 0L2.73 16.03a1.23 1.23 0 0 0 1.03 1.9h16.48a1.23 1.23 0 0 0 1.03-1.9L12.98 2.52zM12 14.5a1 1 0 1 0 0-2 1 1 0 0 0 0 2zm-1-4a1 1 0 1 1 2 0 1 1 0 0 1-2 0z' clip-rule='evenodd' /%3e%3c/svg%3e`,
    title: 'Fast wi-fi',
    description: 'Stay connected with high-speed internet in every property.'
  }, {
    // Ikon Linen & Handuk
    icon: `data:image/svg+xml,%3csvg
			xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' class='w-8 h-8'%3e%3cpath d='M8 2a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h8a2 2 0 0 0 2-2V4a2 2 0 0 0-2-2H8zm6 4H9.5a.5.5 0 0 1 0-1H14a.5.5 0 0 1 0 1zm0 4H9.5a.5.5 0 0 1 0-1H14a.5.5 0 0 1 0 1zm0 4H9.5a.5.5 0 0 1 0-1H14a.5.5 0 0 1 0 1z' /%3e%3c/svg%3e`,
    title: 'Fresh linens & towels',
    description: 'Clean and fresh linens and towels are provided for every stay.'
  }, {
    // Ikon Fasilitas
    icon: `data:image/svg+xml,%3csvg
			xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' class='w-8 h-8'%3e%3cpath d='M12 2a1 1 0 0 1 1 1v2.069a8 8 0 1 1-2 0V3a1 1 0 0 1 1-1zM9.5 13a2.5 2.5 0 1 0 5 0 2.5 2.5 0 0 0-5 0z' /%3e%3c/svg%3e`,
    title: 'Hotel grade amenities',
    description: 'Enjoy premium toiletries and other hotel-standard amenities.'
  }, {
    // Ikon Dapur
    icon: `data:image/svg+xml,%3csvg
			xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' class='w-8 h-8'%3e%3cpath fill-rule='evenodd' d='M4.5 3.75a3 3 0 0 0-3 3v10.5a3 3 0 0 0 3 3h15a3 3 0 0 0 3-3V6.75a3 3 0 0 0-3-3h-15zm4.125 3a.75.75 0 0 0 0 1.5h.375a.75.75 0 0 0 0-1.5h-.375zm2.625.75a.75.75 0 0 1 .75-.75h.375a.75.75 0 0 1 0 1.5h-.375a.75.75 0 0 1-.75-.75zm2.625-.75a.75.75 0 0 0 0 1.5h.375a.75.75 0 0 0 0-1.5h-.375z' clip-rule='evenodd' /%3e%3c/svg%3e`,
    title: 'Fully equipped kitchen',
    description: 'Complete kitchen facilities for your cooking convenience.'
  }, {
    // Ikon Kebersihan
    icon: `data:image/svg+xml,%3csvg
			xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' class='w-8 h-8'%3e%3cpath fill-rule='evenodd' d='M9 2.25a.75.75 0 0 1 .75.75v1.5a.75.75 0 0 1-1.5 0V3a.75.75 0 0 1 .75-.75ZM15 2.25a.75.75 0 0 1 .75.75v1.5a.75.75 0 0 1-1.5 0V3a.75.75 0 0 1 .75-.75ZM7.5 7.5c0 .414.336.75.75.75h7.5a.75.75 0 0 0 0-1.5h-7.5a.75.75 0 0 0-.75.75Z' clip-rule='evenodd' /%3e%3cpath d='M3 9.75a.75.75 0 0 1 .75-.75h16.5a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1-.75-.75ZM3 12a.75.75 0 0 1 .75-.75h16.5a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1-.75-.75ZM3 15a.75.75 0 0 1 .75-.75h16.5a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1-.75-.75ZM3 18a.75.75 0 0 1 .75-.75h16.5a.75.75 0 0 1 0 1.5H3.75a.75.75 0 0 1-.75-.75Z' /%3e%3c/svg%3e`,
    title: 'Professional cleaning',
    description: 'Your space is professionally cleaned before your arrival.'
  }, {
    // Ikon 24/7 Support
    icon: `data:image/svg+xml,%3csvg
			xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='currentColor' class='w-8 h-8'%3e%3cpath fill-rule='evenodd' d='M12 2.25c-5.385 0-9.75 4.365-9.75 9.75s4.365 9.75 9.75 9.75 9.75-4.365 9.75-9.75S17.385 2.25 12 2.25zM12.75 6a.75.75 0 0 0-1.5 0v6c0 .414.336.75.75.75h4.5a.75.75 0 0 0 0-1.5h-3.75V6z' clip-rule='evenodd' /%3e%3c/svg%3e`,
    title: '24/7 guest support',
    description: 'Our team is available around the clock to assist you.'
  }]);
</script>
<template>
  <div>
    <section class="pt-8 md:pt-2 pb-12" style="margin-top: 100px;">
      <div class="mb-8 md:mb-12">
        <Swiper :modules="swiperModules" :slides-per-view="1" :space-between="0" :loop="true" :autoplay="{
                delay: 4000,
                disableOnInteraction: false,
                }" :pagination="{ clickable: true }" :navigation="true" :breakpoints="{
                768: {
                    slidesPerView: 2,
                    spaceBetween: 0, }
                }">
          <SwiperSlide v-for="image in bannerSliderImages" :key="image.id">
            <div class="aspect-video w-full overflow-hidden">
              <img :src="image.url" :alt="product?.title" class="w-full h-full object-cover" />
            </div>
          </SwiperSlide>
        </Swiper>
      </div>
      <AtomsContainer>
        <div v-if="isLoading" class="text-center py-20">
          <p class="text-xl text-gray-600 dark:text-gray-600">Memuat data properti...</p>
          <div class="mt-4 inline-block animate-spin rounded-full h-12 w-12 border-t-4 border-b-4 border-blue-500"></div>
        </div>
        <div v-else-if="product" class="grid grid-cols-1 lg:grid-cols-2 gap-8 md:gap-12">
          <div class="" style="width: 125%;">
            <div class="pb-6">
              <h1 class="text-3xl md:text-4xl font-bold text-gray-800 dark:text-gray-800 mb-2">{{ product.title || "Nama Properti" }}</h1>
              <p class="text-md text-gray-600 dark:text-gray-600 font-medium underline cursor-pointer hover:text-orange-500">
                {{ product.address || "South Kuta, Bali" }}
              </p>
            </div>
            <div class="py-8 border-b border-gray-200 dark:border-gray-200">
              <h2 class="text-2xl font-semibold text-gray-800 dark:text-gray-800 mb-4">Rooms</h2>
              <div class="mt-6 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-2 gap-6">
                <div v-for="room in product.rooms" :key="room.id" class="border rounded-lg shadow-sm overflow-hidden">
                  <div>
                    <img :src="room.media && room.media.length > 0 ? room.media[0].original_url : 'https://via.placeholder.com/400x225?text=No+Image'" alt="Room image" class="w-full h-full object-cover" />
                  </div>
                  <div class="p-4">
                    <h3 class="text-xl font-semibold text-gray-900 mb-2">{{ room.name }}</h3>
                    <div class="text-gray-700 text-sm mb-1"> Available room <span class="font-semibold">{{ room.capacity }}</span>
                    </div>
                    <div class="text-gray-700 text-sm mb-1" v-html="room.description"></div>
                     <div class="text-gray-700 text-sm mb-1">
                      {{ room.breakfast === 0 ? 'Not Included Breakfast' : 'Included Breakfast' }}
                    </div>
                    <div class="text-gray-700 text-sm mb-1"> Capacity: {{ room.guest }} Orang </div>
                    <div class="text-lg font-bold text-gray-800"> Price: {{ formatCurrency(room.daily_rate) }}
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="py-8 border-b border-gray-200 dark:border-gray-200">
              <h2 class="text-2xl font-semibold text-gray-800 dark:text-gray-800 mb-6 text-center md:text-left"> Fasilitas </h2>
              <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-1">
                <div v-for="fasilitas in product.facilities" :key="fasilitas.id" class="p-2 rounded-lg bg-white dark:bg-white shadow-sm border border-gray-200 dark:border-gray-200 transition duration-300 hover:shadow-lg hover:-translate-y-1">
                  <div class="flex items-center gap-1">
                    <div class="flex-shrink-0 flex items-center justify-center w-16 h-16 rounded-full">
                      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={1.5} stroke="currentColor" className="size-4" style="color: black;">
                        <path strokeLinecap="round" strokeLinejoin="round" d="M6.827 6.175A2.31 2.31 0 0 1 5.186 7.23c-.38.054-.757.112-1.134.175C2.999 7.58 2.25 8.507 2.25 9.574V18a2.25 2.25 0 0 0 2.25 2.25h15A2.25 2.25 0 0 0 21.75 18V9.574c0-1.067-.75-1.994-1.802-2.169a47.865 47.865 0 0 0-1.134-.175 2.31 2.31 0 0 1-1.64-1.055l-.822-1.316a2.192 2.192 0 0 0-1.736-1.039 48.774 48.774 0 0 0-5.232 0 2.192 2.192 0 0 0-1.736 1.039l-.821 1.316Z" />
                        <path strokeLinecap="round" strokeLinejoin="round" d="M16.5 12.75a4.5 4.5 0 1 1-9 0 4.5 4.5 0 0 1 9 0ZM18.75 10.5h.008v.008h-.008V10.5Z" />
                      </svg>
                    </div>
                    <div class="text-left">
                      <h3 class="text-md font-semibold text-gray-800 dark:text-gray-800">
                        {{ fasilitas.facility.name }}
                      </h3>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="py-8 border-b border-gray-200 dark:border-gray-200">
              <h2 class="text-2xl font-semibold text-gray-800 dark:text-gray-800 mb-6 text-center md:text-left"> Amenities </h2>
              <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-1">
                <div v-for="item in product.armenities" :key="item.armenity.name" class="p-2 rounded-lg bg-white dark:bg-white shadow-sm border border-gray-200 dark:border-gray-200 transition duration-300 hover:shadow-lg hover:-translate-y-1">
                  <div class="flex items-center gap-1">
                    <div class="flex-shrink-0 flex items-center justify-center w-16 h-16 rounded-full">
                      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" strokeWidth={1.5} stroke="currentColor" className="size-4" style="color: black;">
                        <path strokeLinecap="round" strokeLinejoin="round" d="M6.827 6.175A2.31 2.31 0 0 1 5.186 7.23c-.38.054-.757.112-1.134.175C2.999 7.58 2.25 8.507 2.25 9.574V18a2.25 2.25 0 0 0 2.25 2.25h15A2.25 2.25 0 0 0 21.75 18V9.574c0-1.067-.75-1.994-1.802-2.169a47.865 47.865 0 0 0-1.134-.175 2.31 2.31 0 0 1-1.64-1.055l-.822-1.316a2.192 2.192 0 0 0-1.736-1.039 48.774 48.774 0 0 0-5.232 0 2.192 2.192 0 0 0-1.736 1.039l-.821 1.316Z" />
                        <path strokeLinecap="round" strokeLinejoin="round" d="M16.5 12.75a4.5 4.5 0 1 1-9 0 4.5 4.5 0 0 1 9 0ZM18.75 10.5h.008v.008h-.008V10.5Z" />
                      </svg>
                    </div>
                    <div class="text-left">
                      <h3 class="text-md font-semibold text-gray-800 dark:text-gray-800">
                        {{ item.armenity.name }}
                      </h3>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <div class="py-8 border-b border-gray-200 dark:border-gray-200">
              <h2 class="text-2xl font-semibold text-gray-800 dark:text-gray-800 mb-6 text-center md:text-left">Tag</h2>
              <div class="flex flex-wrap gap-2"> 
                <div v-for="item in product.tags" :key="item.tag.name" class="p-2 rounded-lg bg-white dark:bg-white shadow-sm border border-gray-200 dark:border-gray-200 transition duration-300 hover:shadow-lg hover:-translate-y-1">
                  <div class="flex items-center gap-1">
                    <div class="text-left">
                      <h3 class="text-md font-semibold text-gray-800 dark:text-gray-800">
                        {{ item.tag.name }}
                      </h3>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
          <div class="" style="width: 75%; margin-left: 25%;">
            <div class="sticky top-28">
              <div class="border border-gray-200 dark:border-gray-200 rounded-xl shadow-lg p-6 bg-white dark:bg-white">
                <div class="mb-4">
                  <p class="text-2xl font-bold text-gray-800 dark:text-gray-800">Booking {{ product.title }}</p>
                </div>
                <div class="space-y-4">
                  <div>
                    <label class="text-xs font-semibold mb-1 block dark:text-gray-800">Pilih Ruangan</label>
                    <div class="flex items-center w-full border rounded-md overflow-hidden dark:border-gray-600">
                      <select v-model="selectedRoomId" class="w-full p-2 outline-none focus:ring-1 focus:ring-orange-500 bg-transparent dark:text-gray-800">
                        <option value="" disabled>-- Pilih Ruangan --</option>
                        <option v-for="room in product.rooms" :key="room.id" :value="room.id">
                          {{ room.name }} - {{ formatCurrency(room.daily_rate) }} / hari
                        </option>
                      </select>
                    </div>
                  </div>
                  <div>
                    <label class="text-xs font-semibold mb-1 block dark:text-gray-800">Tanggal Checkin - Checkout</label>
                    <div class="flex items-center w-full border rounded-md overflow-hidden dark:border-gray-600">
                      <input type="date" v-model="checkinDate" class="w-1/2 p-2 border-r dark:border-gray-600 outline-none focus:ring-1 focus:ring-orange-500 bg-transparent dark:text-gray-800">
                      <input type="date" v-model="checkoutDate" class="w-1/2 p-2 outline-none focus:ring-1 focus:ring-orange-500 bg-transparent dark:text-gray-800">
                    </div>
                  </div>
                  <div class="relative">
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
                  <div>
                    <label class="text-xs font-semibold mb-1 block dark:text-gray-800">PROMO</label>
                    <input type="text" placeholder="Masukkan kode promo" class="w-full px-3 py-2 border rounded-md outline-none focus:ring-1 focus:ring-orange-500 bg-transparent dark:border-gray-600 dark:text-gray-800">
                  </div>
                  <button @click="goCheckout()" class="w-full py-3 bg-[#0E2B4E] text-white rounded-lg font-bold hover:bg-orange-600 transition-colors"> Checkout </button>
                </div>
              </div>
            </div>
          </div>
        </div>
        <div v-else class="text-center py-20">
          <p class="text-xl text-gray-600 dark:text-gray-300">Maaf, properti tidak ditemukan.</p>
          <NuxtLink to="/" class="mt-6 inline-block px-6 py-3 bg-blue-600 text-white font-semibold rounded-lg">Kembali ke Beranda</NuxtLink>
        </div>
      </AtomsContainer>
    </section>
  </div>
</template>
<style scoped>
  /* Styling untuk thumbnail scrollbar (sudah ada) */
  .scrollbar-thin {
    /* ... */
  }

  /* ... sisa styling scrollbar ... */
  /* [STYLING BARU UNTUK SWIPER DITAMBAHKAN DI SINI] */
  :deep(.swiper-button-next),
  :deep(.swiper-button-prev) {
    color: #0151CA;
    /* Warna biru sesuai tema Anda */
    background-color: rgba(255, 255, 255, 0.8);
    border-radius: 50%;
    width: 40px;
    height: 40px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    transition: background-color 0.2s;
  }

  :deep(.swiper-button-next:hover),
  :deep(.swiper-button-prev:hover) {
    background-color: white;
  }

  :deep(.swiper-button-next::after),
  :deep(.swiper-button-prev::after) {
    font-size: 16px;
    font-weight: bold;
  }

  :deep(.swiper-pagination-bullet) {
    background-color: #0151CA;
    /* Warna biru */
    opacity: 0.5;
  }

  :deep(.swiper-pagination-bullet-active) {
    opacity: 1;
  }

  .scrollbar-thin {
    scrollbar-width: thin;
    scrollbar-color: var(--scrollbar-thumb) var(--scrollbar-track);
  }

  .scrollbar-thin::-webkit-scrollbar {
    height: 8px;
    width: 8px;
  }

  .scrollbar-thin::-webkit-scrollbar-track {
    background: var(--scrollbar-track);
    border-radius: 4px;
  }

  .scrollbar-thin::-webkit-scrollbar-thumb {
    background-color: var(--scrollbar-thumb);
    border-radius: 4px;
    border: 2px solid var(--scrollbar-track);
  }

  :root {
    --scrollbar-thumb: #a0aec0;
    /* gray-400 */
    --scrollbar-track: transparent;
  }

  .dark {
    --scrollbar-thumb: #4a5568;
    /* gray-600 */
  }

  .dark .prose a {
    color: theme('colors.blue.400');
  }

  .dark .prose a:hover {
    color: theme('colors.blue.300');
  }

  .group:hover .group-hover\:scale-110 {
    transform: scale(1.10);
  }
</style>