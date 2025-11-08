<script setup lang="ts">
import { ref, onMounted, computed, watch } from 'vue';
import { useRoute } from 'vue-router';
import { useHead } from '#app'; // Nuxt 3 composable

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
  date: string; // Tanggal publikasi
  category?: ProductCategory;
  price?: number;
  formattedPrice?: string; // Harga yang sudah diformat
  rating?: number; // Tambahan: Rating produk (misal 4.5)
  reviewCount?: number; // Tambahan: Jumlah penilaian
  soldCount?: number; // Tambahan: Jumlah terjual
  // Tambahkan field lain jika ada dari API, misal: stock, SKU, dll.
}

const route = useRoute();
const product = ref<Product | null>(null);
const isLoading = ref(true);
const selectedImageIndex = ref(0);
const isFavorited = ref(false); // State untuk tombol favorit

// Data dummy untuk thumbnail
const dummyThumbnailImages = ref<MediaItem[]>([
  { id: 'dummy-1', original_url: '/images/produk-1.png' },
  { id: 'dummy-2', original_url: '/images/produk-1.png' },
  { id: 'dummy-3', original_url: '/images/produk-1.png' },
  { id: 'dummy-4', original_url: '/images/produk-1.png' },
  { id: 'dummy-5', original_url: '/images/produk-1.png' },
  { id: 'dummy-5', original_url: '/images/produk-1.png' },
  { id: 'dummy-5', original_url: '/images/produk-1.png' },
]);

const mainImageUrl = computed(() => {
  return dummyThumbnailImages.value[selectedImageIndex.value]?.original_url || '/images/placeholder-product.png';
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
    const response = await fetch(
      `https://cms-katering.karuhundeveloper.com/api/product/${id}`
    );
    if (!response.ok) {
      product.value = null;
      isLoading.value = false;
      console.error(`Error fetching product: ${response.status}`);
      return;
    }
    const data = await response.json();

    if (data && data.data) {
      const apiProduct = data.data;
      product.value = {
        id: apiProduct.id,
        title: apiProduct.title,
        apiImages: apiProduct.media || [],
        content: apiProduct.content || 'Deskripsi tidak tersedia.',
        date: apiProduct.created_at
          ? new Date(apiProduct.created_at).toLocaleDateString("id-ID", {
              day: "numeric",
              month: "long",
              year: "numeric",
            })
          : "-",
        category: apiProduct.category,
        price: apiProduct.price,
        formattedPrice: apiProduct.price ? formatCurrency(apiProduct.price) : 'Hubungi Kami',
        // Placeholder data untuk info tambahan, sesuaikan dengan API Anda
        rating: apiProduct.rating || 4.8, // Contoh
        reviewCount: apiProduct.review_count || 72, // Contoh
        soldCount: apiProduct.sold_count || 150, // Contoh
      };
    } else {
      product.value = null;
    }
  } catch (error) {
    console.error("Gagal memuat data produk:", error);
    product.value = null;
  } finally {
    isLoading.value = false;
  }
};

const limitWords = (text: string, maxWords: number) => {
  if (!text) return "";
  const words = text.split(" ");
  if (words.length <= maxWords) return text;
  return words.slice(0, maxWords).join(" ") + "...";
};

watch(product, (newProduct) => {
  if (process.client || process.server) {
    useHead(computed(() => {
      if (newProduct) {
        const ogImageUrl = newProduct.apiImages && newProduct.apiImages.length > 0 
                            ? newProduct.apiImages[0].original_url 
                            : (dummyThumbnailImages.value[0]?.original_url || '/og-image-default.png');
        const pageUrl = `https://katering.karuhundeveloper.com/produk/${newProduct.id}`;
        const descriptionContent = limitWords(newProduct.content, 30);

        return {
          title: `${newProduct.title} - PRODUCT DIGITAL`,
          htmlAttrs: { lang: "id" },
          meta: [
            { name: "description", content: descriptionContent },
            { name: "keywords", content: `PRODUCT DIGITAL, ${newProduct.title}, ${newProduct.category?.name || 'katering'}, makanan sehat, pesan ${newProduct.title}` },
            { name: "robots", content: "index, follow" },
            { property: "og:title", content: `${newProduct.title} - PRODUCT DIGITAL` },
            { property: "og:description", content: descriptionContent },
            { property: "og:image", content: ogImageUrl },
            { property: "og:url", content: pageUrl },
            { property: "og:type", content: "product" },
            { property: "product:price:amount", content: newProduct.price?.toString() || '0' },
            { property: "product:price:currency", content: "IDR" },
            { name: "twitter:card", content: "summary_large_image" },
            { name: "twitter:title", content: `${newProduct.title} - PRODUCT DIGITAL` },
            { name: "twitter:description", content: descriptionContent },
            { name: "twitter:image", content: ogImageUrl },
          ],
          link: [
            { rel: "icon", type: "image/png", href: "/logo-bugarrasa-favicon.png" },
            { rel: "canonical", href: pageUrl },
          ],
        };
      }
      return {
        title: "Detail Produk - PRODUCT DIGITAL",
        htmlAttrs: { lang: "id" },
        meta: [
            { name: "description", content: "Lihat detail produk katering sehat dan lezat dari PRODUCT DIGITAL." },
            { name: "keywords", content: "PRODUCT DIGITAL, detail produk, katering, makanan sehat" },
        ],
        link: [
            { rel: "icon", type: "image/png", href: "/logo-bugarrasa-favicon.png" },
            { rel: "canonical", href: `https://katering.karuhundeveloper.com${route.fullPath}` },
        ],
      };
    }));
  }
}, { immediate: true });

onMounted(() => {
  const productId = route.params.id;
  if (productId) {
    fetchProduk(productId);
  } else {
    console.error("ID Produk tidak ditemukan di route.");
    isLoading.value = false;
  }
});

const thumbnailScrollContainer = ref<HTMLElement | null>(null);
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
  }, { immediate: true, deep: true });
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
  // Implementasi logika beli sekarang (misal, redirect ke checkout)
};

</script>

<template>
  <div> 
    <section class="pt-8 md:pt-12 pb-12 mt-28">
      <AtomsContainer>
        <div v-if="isLoading" class="text-center py-20">
          <p class="text-xl text-gray-600 dark:text-gray-300">Memuat data produk...</p>
          <div class="mt-4 inline-block animate-spin rounded-full h-12 w-12 border-t-4 border-b-4 border-blue-500"></div>
        </div>
        <div v-else-if="product" class="grid grid-cols-1 lg:grid-cols-2 gap-8 md:gap-12">
          <div class="w-full">
            <div class="relative group w-full aspect-[4/3] overflow-hidden rounded-lg shadow-lg border border-gray-200 dark:border-gray-700 mb-4">
              <img
                :src="mainImageUrl"
                :alt="`Gambar utama ${product.title}`"
                class="w-full h-full object-cover transition-transform duration-300 ease-in-out group-hover:scale-110"
                @error="event => { if (event.target) (event.target as HTMLImageElement).src = '/images/placeholder-product.png'; }"
              />
            </div>

            <div class="relative" v-if="thumbnailSliderImages.length > 0">
              <button
                v-show="canScrollLeft"
                @click="scrollThumbnails('left')"
                class="absolute left-0 top-1/2 -translate-y-1/2 -ml-3 z-10 bg-white/90 hover:bg-white dark:bg-gray-800/90 dark:hover:bg-gray-700 p-2 rounded-full shadow-md transition-opacity"
                aria-label="Scroll thumbnails left"
              >
                <svg class="w-5 h-5 text-gray-700 dark:text-gray-200" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path></svg>
              </button>
              <div ref="thumbnailScrollContainer" class="flex space-x-2 overflow-x-auto pb-2 scrollbar-thin scrollbar-thumb-gray-300 dark:scrollbar-thumb-gray-600 scrollbar-track-transparent">
                <div
                  v-for="(img, index) in thumbnailSliderImages"
                  :key="img.id || index"
                  @click="selectImage(index)"
                  :class="[
                    'w-20 h-20 md:w-24 md:h-24 rounded-md overflow-hidden cursor-pointer border-2 transition-all duration-200 flex-shrink-0',
                    selectedImageIndex === index ? 'border-blue-500 shadow-md scale-105' : 'border-transparent hover:border-blue-300 dark:hover:border-blue-600 opacity-70 hover:opacity-100'
                  ]"
                >
                  <img
                    :src="img.original_url"
                    :alt="`Thumbnail ${index + 1}`"
                    class="w-full h-full object-cover"
                    @error="event => { if (event.target) (event.target as HTMLImageElement).src = '/images/placeholder-thumbnail.png'; }"
                  />
                </div>
              </div>
              <button
                v-show="canScrollRight"
                @click="scrollThumbnails('right')"
                class="absolute right-0 top-1/2 -translate-y-1/2 -mr-3 z-10 bg-white/90 hover:bg-white dark:bg-gray-800/90 dark:hover:bg-gray-700 p-2 rounded-full shadow-md transition-opacity"
                aria-label="Scroll thumbnails right"
              >
                 <svg class="w-5 h-5 text-gray-700 dark:text-gray-200" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
              </button>
            </div>
             <div v-else class="text-center text-sm text-gray-500 py-4">
              Tidak ada gambar thumbnail.
            </div>

            <div class="mt-6 pt-4 border-t border-gray-200 dark:border-gray-700">
                <p class="text-sm font-medium text-gray-700 dark:text-gray-300 mb-2">Bagikan produk ini:</p>
                <div class="flex space-x-3">
                    <button @click="shareOnSocialMedia('facebook')" aria-label="Share on Facebook" class="p-2 rounded-full bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition-colors">
                        <svg class="w-5 h-5 text-blue-600" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M9 8h-3v4h3v12h5v-12h3.642l.358-4h-4v-1.667c0-.955.192-1.333 1.115-1.333h2.885v-5h-3.808c-3.596 0-5.192 1.583-5.192 4.615v3.385z"></path></svg>
                    </button>
                    <button @click="shareOnSocialMedia('twitter')" aria-label="Share on Twitter" class="p-2 rounded-full bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition-colors">
                         <svg class="w-5 h-5 text-sky-500" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-.422.724-.665 1.56-.665 2.452 0 1.735.884 3.273 2.23 4.175-.813-.026-1.583-.249-2.258-.616v.054c0 2.424 1.72 4.44 3.992 4.903-.418.112-.863.171-1.324.171-.321 0-.633-.031-.936-.087.635 1.984 2.481 3.439 4.672 3.481-1.709 1.342-3.868 2.142-6.217 2.142-.404 0-.802-.023-1.195-.069 2.202 1.408 4.821 2.226 7.661 2.226 9.193 0 14.224-7.617 14.224-14.225 0-.215-.005-.428-.014-.64.975-.703 1.82-1.575 2.491-2.588z"></path></svg>
                    </button>
                    <button @click="shareOnSocialMedia('whatsapp')" aria-label="Share on WhatsApp" class="p-2 rounded-full bg-gray-100 hover:bg-gray-200 dark:bg-gray-700 dark:hover:bg-gray-600 transition-colors">
                        <svg class="w-5 h-5 text-green-500" fill="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892l-.001-.001c-2.009 0-3.96-.571-5.688-1.626l-6.335 1.654zm4.893-17.085c-1.926 1.926-3.008 4.491-3.008 7.188 0 5.756 4.681 10.437 10.437 10.437 1.956 0 3.803-.594 5.366-1.69l.343-.225 3.984 1.041-1.062-3.895-.273-.436c1.133-1.667 1.799-3.639 1.799-5.748.001-5.755-4.682-10.436-10.438-10.436-2.708 0-5.277 1.084-7.187 3.01z"></path></svg>
                    </button>
                </div>
            </div>
          </div>
          
          <div class="w-full lg:order-first">
            <h1 class="text-2xl md:text-3xl font-bold text-gray-800 dark:text-gray-100 mb-2">{{ product.title }}</h1>
            
            <div class="flex items-center space-x-3 mb-3 text-sm text-gray-600 dark:text-gray-400">
                <div class="flex items-center">
                    <span class="font-semibold text-yellow-500 mr-1">{{ product.rating?.toFixed(1) || 'N/A' }}</span>
                    <template v-for="star in 5" :key="`star-${star}`">
                        <svg v-if="product.rating && star <= Math.floor(product.rating)" class="w-4 h-4 text-yellow-400 fill-current" viewBox="0 0 20 20"><path d="M10 15l-5.878 3.09 1.123-6.545L.489 6.91l6.572-.955L10 0l2.939 5.955 6.572.955-4.756 4.635 1.123 6.545z"/></svg>
                        <svg v-else-if="product.rating && star - 0.5 <= product.rating" class="w-4 h-4 text-yellow-400 fill-current" viewBox="0 0 20 20"> <path d="M10 15l-5.878 3.09 1.123-6.545L.489 6.91l6.572-.955L10 0l2.939 5.955 6.572.955-4.756 4.635 1.123 6.545z"/>
                            <path fill="#FFF" d="M10 0v15l2.939-5.955 6.572.955-4.756-4.635 1.123-6.545z"  v-if="product.rating && star - 0.5 <= product.rating" /> </svg>
                        <svg v-else class="w-4 h-4 text-gray-300 dark:text-gray-600 fill-current" viewBox="0 0 20 20"><path d="M10 15l-5.878 3.09 1.123-6.545L.489 6.91l6.572-.955L10 0l2.939 5.955 6.572.955-4.756 4.635 1.123 6.545z"/></svg>
                    </template>
                </div>
                <span class="border-l border-gray-300 dark:border-gray-600 h-4"></span>
                <span>{{ product.reviewCount || 0 }} Penilaian</span>
                <span class="border-l border-gray-300 dark:border-gray-600 h-4"></span>
                <span>{{ product.soldCount || 0 }} Terjual</span>
            </div>

            <p v-if="product.category" class="text-sm text-blue-600 dark:text-blue-400 font-medium mb-4">
              Kategori: {{ product.category.name }}
            </p>
            
            <div class="mb-6">
              <span class="text-3xl md:text-4xl font-bold text-orange-600 dark:text-orange-400">{{ product.formattedPrice }}</span>
            </div>

            <div class="flex flex-col sm:flex-row items-center gap-3 mb-6">
              <button
                @click="addToCart"
                class="w-full sm:w-auto bg-orange-100 hover:bg-orange-200 text-orange-600 border border-orange-500 font-semibold py-3 px-6 rounded-lg shadow-sm transition-colors duration-200 flex items-center justify-center text-md"
              >
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
                </svg>
                Tambah ke Keranjang
              </button>
               <button
                @click="buyNow"
                class="w-full sm:w-auto bg-[#0151CA] hover:bg-blue-700 text-white font-semibold py-3 px-8 rounded-lg shadow-md transition-colors duration-200 flex items-center justify-center text-md"
              >
                Beli Sekarang
              </button>
              <button @click="toggleFavorite" :class="['p-3 rounded-lg border transition-colors duration-200', isFavorited ? 'bg-red-100 border-red-500 text-red-500' : 'bg-gray-100 hover:bg-gray-200 border-gray-300 dark:bg-gray-700 dark:hover:bg-gray-600 dark:border-gray-600']" aria-label="Favoritkan">
                  <svg v-if="isFavorited" class="w-6 h-6 fill-current" viewBox="0 0 20 20"><path d="M3.172 5.172a4 4 0 015.656 0L10 6.343l1.172-1.171a4 4 0 115.656 5.656L10 17.657l-6.828-6.829a4 4 0 010-5.656z"></path></svg>
                  <svg v-else class="w-6 h-6 text-gray-500 dark:text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"></path></svg>
              </button>
            </div>
            <p class="text-xs text-gray-500 dark:text-gray-400 mt-3">Tanggal Publikasi: {{ product.date }}</p>
            <div v-if="product && product.content" class="mt-10 md:mt-8 pt-8 border-gray-200 dark:border-gray-700">
              <h2 class="text-xl md:text-2xl font-semibold text-gray-800 dark:text-gray-100 mb-4">Deskripsi Produk</h2>
              <div
                class="prose prose-sm sm:prose lg:prose-lg xl:prose-xl max-w-none dark:prose-invert text-gray-700 dark:text-gray-300 leading-relaxed text-justify"
                v-html="product.content"
              ></div>
            </div>
          </div>

        </div>
        <div v-else class="text-center py-20">
          <p class="text-xl text-gray-600 dark:text-gray-300">Maaf, produk tidak ditemukan atau tidak dapat dimuat.</p>
          <NuxtLink to="/produk" class="mt-6 inline-block px-6 py-3 bg-blue-600 text-white font-semibold rounded-lg hover:bg-blue-700 transition-colors">
            Kembali ke Daftar Produk
          </NuxtLink>
        </div>
      </AtomsContainer>
    </section>

    <a
      href="https://wa.me/628123456789"
      target="_blank"
      class="fixed bottom-8 right-6 bg-green-500 hover:bg-green-600 text-white p-4 rounded-full shadow-xl flex items-center justify-center transition-transform transform hover:scale-110 z-30"
      aria-label="Hubungi via WhatsApp"
    >
      <img src="/images/icon-whatsapp.svg" alt="WhatsApp" class="w-7 h-7" />
    </a>
  </div>
</template>

<style scoped>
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
  --scrollbar-thumb: #a0aec0; /* gray-400 */
  --scrollbar-track: transparent;
}
.dark {
  --scrollbar-thumb: #4a5568; /* gray-600 */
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
