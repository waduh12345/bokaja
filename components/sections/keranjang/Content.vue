<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';
const router = useRouter();
// Interface untuk item dalam keranjang
interface CartItem {
  id: number;
  name: string;
  image: string; // URL atau path ke gambar produk
  price: number;
  quantity: number;
  // Tambahkan properti lain jika perlu, misal: varian, ukuran, dll.
  // variant?: string;
}

// State untuk item dalam keranjang belanja
const cartItems = ref<CartItem[]>([
  // Contoh data item dalam keranjang
  {
    id: 1,
    name: "Produk Digital Kreatif A",
    image: "/images/produk-1.png", // Ganti dengan URL gambar produk Anda
    price: 150000,
    quantity: 2,
  },
  {
    id: 2,
    name: "Layanan Desain Grafis Paket Basic",
    image: "/images/produk-1.png", // Ganti dengan URL gambar produk Anda
    price: 500000,
    quantity: 1,
  },
  {
    id: 3,
    name: "Template Presentasi Premium",
    image: "/images/produk-1.png", // Ganti dengan URL gambar produk Anda
    price: 75000,
    quantity: 3,
  },
]);

const shippingCost = ref<number>(20000);

// Fungsi untuk menghapus item dari keranjang
const removeItem = (itemId: number) => {
  cartItems.value = cartItems.value.filter(item => item.id !== itemId);
};

// Fungsi untuk menambah kuantitas item
const increaseQuantity = (itemId: number) => {
  const item = cartItems.value.find(item => item.id === itemId);
  if (item) {
    item.quantity++;
  }
};

// Fungsi untuk mengurangi kuantitas item
const decreaseQuantity = (itemId: number) => {
  const item = cartItems.value.find(item => item.id === itemId);
  if (item && item.quantity > 1) {
    item.quantity--;
  } else if (item && item.quantity === 1) {
    // Opsional: hapus item jika kuantitas menjadi 0
    // removeItem(itemId);
    // Atau biarkan 1 sebagai minimal, tergantung kebutuhan
  }
};

// Computed property untuk menghitung subtotal
const cartSubtotal = computed(() => {
  return cartItems.value.reduce((total, item) => total + (item.price * item.quantity), 0);
});

// Computed property untuk menghitung total item
const totalItemsInCart = computed(() => {
  return cartItems.value.reduce((total, item) => total + item.quantity, 0);
});

// Computed property untuk menghitung total keseluruhan
const grandTotal = computed(() => {
  return cartSubtotal.value + shippingCost.value; // Tambahkan pajak atau diskon jika ada
});

const formatCurrency = (value: number) => {
  return new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(value);
};

const proceedToCheckout = () => {
  if (cartItems.value.length === 0) {
    alert("Keranjang Anda kosong. Silakan tambahkan produk terlebih dahulu.");
    return;
  }
  // Logika untuk melanjutkan ke pembayaran
  console.log('Melanjutkan ke Pembayaran dengan item:', cartItems.value);
  alert(`Proses checkout belum diimplementasikan. Total: ${formatCurrency(grandTotal.value)}`);
  router.push('/checkout');
  // Di sini Anda akan mengarahkan pengguna ke halaman checkout atau memproses pembayaran
};

const continueShopping = () => {
  // Arahkan pengguna kembali ke halaman produk atau homepage
  console.log('Melanjutkan Belanja');
  alert("Kembali ke halaman produk (belum diimplementasikan).");
  // Contoh: router.push('/products');
};

</script>

<template>
  <section class="py-8 md:py-12 bg-gray-50 dark:bg-gray-50">
    <AtomsContainer>
      <div v-if="cartItems.length === 0" class="text-center py-10">
        <svg xmlns="http://www.w3.org/2000/svg" class="mx-auto h-16 w-16 text-gray-400 dark:text-gray-500" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
        </svg>
        <p class="mt-4 text-lg text-gray-600 dark:text-gray-300">Keranjang belanja Anda kosong.</p>
        <p class="mt-2 text-sm text-gray-500 dark:text-gray-400">Tambahkan beberapa produk untuk memulai.</p>
        <button
            @click="continueShopping"
            class="mt-6 px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-lg shadow-md transition-colors duration-200"
          >
            Lanjutkan Belanja
          </button>
      </div>

      <div v-else class="lg:flex lg:gap-8">
        <div class="lg:w-2/3">
          <h2 class="text-xl font-semibold text-gray-700 dark:text-gray-700 mb-6">
            Detail Pesanan ({{ totalItemsInCart }} item)
          </h2>
          <div class="space-y-4">
            <div
              v-for="item in cartItems"
              :key="item.id"
              class="bg-white dark:bg-white rounded-lg shadow-md p-4 md:p-6 flex flex-col md:flex-row items-center gap-4"
            >
              <img :src="item.image" :alt="item.name" class="w-24 h-24 md:w-28 md:h-28 object-cover rounded-md border border-gray-200 dark:border-gray-700">
              <div class="flex-grow text-center md:text-left" style="width: 100%;">
                <h3 class="text-lg font-semibold text-gray-800 dark:text-gray-800">{{ item.name }}</h3>
                <p class="text-sm text-gray-500 dark:text-gray-400">{{ formatCurrency(item.price) }} / item</p>
              </div>
              <div class="flex items-center gap-3 my-3 md:my-0">
                <button
                  @click="decreaseQuantity(item.id)"
                  class="px-3 py-1 border border-gray-300 dark:border-gray-300 rounded-md hover:bg-gray-100 dark:hover:bg-gray-100 transition-colors text-gray-700 dark:text-gray-700"
                  aria-label="Kurangi kuantitas"
                >
                  &minus;
                </button>
                <span class="w-10 text-center text-gray-700 dark:text-gray-700">{{ item.quantity }}</span>
                <button
                  @click="increaseQuantity(item.id)"
                  class="px-3 py-1 border border-gray-300 dark:border-gray-300 rounded-md hover:bg-gray-100 dark:hover:bg-gray-100 transition-colors text-gray-700 dark:text-gray-700"
                  aria-label="Tambah kuantitas"
                >
                  &plus;
                </button>
              </div>
              <div class="text-right md:text-right w-full md:w-auto">
                <p class="text-base font-semibold text-gray-800 dark:text-gray-800">
                  {{ formatCurrency(item.price * item.quantity) }}
                </p>
                <button
                  @click="removeItem(item.id)"
                  class="mt-1 text-xs text-red-500 hover:text-red-700 dark:hover:text-red-400 transition-colors"
                >
                  Hapus
                </button>
              </div>
            </div>
          </div>
        </div>

        <div class="lg:w-1/3 mt-8 lg:mt-0">
          <div class="bg-white dark:bg-white rounded-lg shadow-md p-6 sticky top-24">
            <h2 class="text-xl font-semibold text-gray-700 dark:text-gray-700 mb-6 border-b dark:border-gray-700 pb-4">
              Ringkasan Belanja
            </h2>
            <div class="space-y-3 text-gray-600 dark:text-gray-600">
              <div class="flex justify-between">
                <span>Subtotal ({{ totalItemsInCart }} item)</span>
                <span class="font-medium">{{ formatCurrency(cartSubtotal) }}</span>
              </div>
              <div class="flex justify-between">
                <span>Biaya Pengiriman</span>
                <span class="font-medium">{{ formatCurrency(shippingCost) }}</span>
              </div>
              <div class="border-t dark:border-gray-700 my-3"></div>
              <div class="flex justify-between text-lg font-semibold text-gray-800 dark:text-gray-800">
                <span>Total Pembayaran</span>
                <span>{{ formatCurrency(grandTotal) }}</span>
              </div>
            </div>
            <button
              @click="proceedToCheckout"
              class="w-full mt-8 px-6 py-3 bg-[#0E2B4E] text-white font-semibold rounded-lg shadow-md transition-colors duration-200 disabled:opacity-50"
              :disabled="cartItems.length === 0"
            >
              Lanjutkan ke Pembayaran
            </button>
            <button
              @click="continueShopping"
              class="w-full mt-3 px-6 py-3 bg-transparent hover:bg-gray-100 dark:hover:bg-gray-100 text-blue-600 dark:text-blue-600 font-semibold rounded-lg border border-blue-600 dark:border-blue-400 transition-colors duration-200"
            >
              Lanjutkan Belanja
            </button>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>

<style scoped>
/* Gaya spesifik untuk halaman keranjang belanja jika diperlukan */
/* Tailwind CSS sudah menangani sebagian besar styling. */
/* Anda mungkin ingin menambahkan transisi atau efek khusus di sini. */

/* Contoh: memastikan gambar produk tidak terlalu besar atau kecil */
/* img {
  max-width: 100px;
  max-height: 100px;
} */

.sticky {
  position: -webkit-sticky; /* Safari */
  position: sticky;
}

.top-24 {
  top: 6rem; /* Sesuaikan dengan tinggi header Anda jika ada header fixed */
}
</style>