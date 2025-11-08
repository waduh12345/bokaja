<script setup lang="ts">
import { ref, computed, watch } from 'vue';

// --- DATA DARI KERANJANG (Diasumsikan sudah ada) ---
interface CartItem {
  id: number;
  name: string;
  image: string;
  price: number;
  quantity: number;
}

const cartItems = ref<CartItem[]>([
  { id: 1, name: "Produk Digital Kreatif A", image: "/images/produk-1.png", price: 150000, quantity: 2 },
  { id: 2, name: "Layanan Desain Grafis Paket Basic", image: "/images/produk-1.png", price: 500000, quantity: 1 },
  { id: 3, name: "Template Presentasi Premium", image: "/images/produk-1.png", price: 75000, quantity: 3 },
]);
const shippingCost = ref<number>(20000);

// Computed properties dari keranjang (tetap relevan untuk ringkasan)
const cartSubtotal = computed(() => cartItems.value.reduce((total, item) => total + (item.price * item.quantity), 0));
const totalItemsInCart = computed(() => cartItems.value.reduce((total, item) => total + item.quantity, 0));
const grandTotal = computed(() => cartSubtotal.value + shippingCost.value);
const formatCurrency = (value: number) => new Intl.NumberFormat('id-ID', { style: 'currency', currency: 'IDR', minimumFractionDigits: 0 }).format(value);
// --- END OF DATA DARI KERANJANG ---

// --- STATE UNTUK CHECKOUT ---
interface Address {
  fullName: string;
  phone: string;
  email: string;
  address1: string;
  address2?: string;
  city: string;
  province: string;
  postalCode: string;
  country: string;
}

const shippingAddress = ref<Address>({
  fullName: '',
  phone: '',
  email: '',
  address1: '',
  city: '',
  province: '',
  postalCode: '',
  country: 'Indonesia',
});

const billingAddress = ref<Address>({
  fullName: '',
  phone: '',
  email: '',
  address1: '',
  city: '',
  province: '',
  postalCode: '',
  country: 'Indonesia',
});

const sameAsShipping = ref(true);
const paymentMethod = ref<string>('bankTransfer'); // 'bankTransfer', 'creditCard', 'eWallet'

interface CreditCardInfo {
  cardNumber: string;
  expiryDate: string; // MM/YY
  cvv: string;
  cardHolderName: string;
}
const creditCardInfo = ref<CreditCardInfo>({
  cardNumber: '',
  expiryDate: '',
  cvv: '',
  cardHolderName: '',
});

// Sinkronisasi alamat penagihan jika "Sama dengan alamat pengiriman" dicentang
watch(sameAsShipping, (isSame) => {
  if (isSame) {
    billingAddress.value = { ...shippingAddress.value };
  } else {
    // Kosongkan alamat penagihan atau biarkan pengguna mengisinya
    billingAddress.value = { fullName: '', phone: '', email: '', address1: '', city: '', province: '', postalCode: '', country: 'Indonesia' };
  }
});
watch(shippingAddress, (newAddress) => {
    if(sameAsShipping.value) {
        billingAddress.value = { ...newAddress };
    }
}, { deep: true });


const placeOrder = () => {
  if (cartItems.value.length === 0) {
    alert("Keranjang Anda kosong.");
    return;
  }

  // Validasi sederhana (bisa diperluas)
  if (!shippingAddress.value.fullName || !shippingAddress.value.address1 || !shippingAddress.value.city || !shippingAddress.value.phone || !shippingAddress.value.email) {
    alert("Harap lengkapi semua field alamat pengiriman yang wajib diisi.");
    return;
  }
  if (!sameAsShipping.value && (!billingAddress.value.fullName || !billingAddress.value.address1 || !billingAddress.value.city)) {
    alert("Harap lengkapi semua field alamat penagihan yang wajib diisi.");
    return;
  }
  if (paymentMethod.value === 'creditCard') {
    if(!creditCardInfo.value.cardNumber || !creditCardInfo.value.expiryDate || !creditCardInfo.value.cvv || !creditCardInfo.value.cardHolderName) {
        alert("Harap lengkapi semua informasi kartu kredit.");
        return;
    }
    // Tambahkan validasi format kartu kredit jika perlu
  }


  console.log('Order Ditempatkan:', {
    shipping: shippingAddress.value,
    billing: sameAsShipping.value ? shippingAddress.value : billingAddress.value,
    payment: paymentMethod.value,
    ...(paymentMethod.value === 'creditCard' && { creditCard: creditCardInfo.value }),
    items: cartItems.value,
    total: grandTotal.value,
  });
  alert(`Pesanan Anda telah dibuat (simulasi)! Total: ${formatCurrency(grandTotal.value)}`);
  // Di sini Anda akan mengirim data ke backend, memproses pembayaran, lalu mungkin mengosongkan keranjang dan mengarahkan ke halaman sukses.
  // cartItems.value = []; // Kosongkan keranjang setelah berhasil
};

const provinces = ref([ // Contoh daftar provinsi
  "DKI Jakarta", "Jawa Barat", "Jawa Tengah", "Jawa Timur", "Banten", "Yogyakarta"
]);

// Fungsi ini tidak lagi relevan di halaman checkout, pengguna harus kembali ke keranjang untuk mengubahnya.
// const removeItem = ...
// const increaseQuantity = ...
// const decreaseQuantity = ...

const backToCart = () => {
  alert("Kembali ke halaman keranjang (belum diimplementasikan).");
  // Contoh: router.push('/cart');
};

</script>

<template>
  <section class="py-8 md:py-12 bg-gray-50 dark:bg-gray-50">
    <AtomsContainer>
      <div v-if="cartItems.length === 0" class="text-center py-10">
        <svg xmlns="http://www.w3.org/2000/svg" class="mx-auto h-16 w-16 text-gray-400 dark:text-gray-400" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="1">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
        </svg>
        <p class="mt-4 text-lg text-gray-600 dark:text-gray-600">Keranjang belanja Anda kosong.</p>
        <p class="mt-2 text-sm text-gray-500 dark:text-gray-500">Tidak ada item untuk di-checkout.</p>
         <button
            @click="backToCart" class="mt-6 px-6 py-3 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-lg shadow-md transition-colors duration-200"
          >
            Kembali Belanja
          </button>
      </div>

      <div v-else class="lg:flex lg:gap-8">
        <div class="lg:w-2/3">
          <h1 class="text-2xl md:text-3xl font-semibold text-gray-800 dark:text-gray-800 mb-6">
            Checkout
          </h1>

          <div class="bg-white dark:bg-white rounded-lg shadow-md p-6 mb-6">
            <h2 class="text-xl font-semibold text-gray-700 dark:text-gray-700 mb-4">Alamat Pengiriman</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label for="shipFullName" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nama Lengkap*</label>
                <input type="text" id="shipFullName" v-model="shippingAddress.fullName" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
              <div>
                <label for="shipPhone" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nomor Telepon*</label>
                <input type="tel" id="shipPhone" v-model="shippingAddress.phone" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
              <div class="md:col-span-2">
                <label for="shipEmail" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Alamat Email*</label>
                <input type="email" id="shipEmail" v-model="shippingAddress.email" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
              <div class="md:col-span-2">
                <label for="shipAddress1" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Alamat Lengkap*</label>
                <textarea id="shipAddress1" v-model="shippingAddress.address1" rows="3" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5"></textarea>
              </div>
               <div>
                <label for="shipCity" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Kota/Kabupaten*</label>
                <input type="text" id="shipCity" v-model="shippingAddress.city" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
              <div>
                <label for="shipProvince" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Provinsi*</label>
                 <select id="shipProvince" v-model="shippingAddress.province" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
                    <option value="">Pilih Provinsi</option>
                    <option v-for="prov in provinces" :key="prov" :value="prov">{{ prov }}</option>
                </select>
              </div>
              <div>
                <label for="shipPostalCode" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Kode Pos*</label>
                <input type="text" id="shipPostalCode" v-model="shippingAddress.postalCode" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
               <div>
                <label for="shipCountry" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Negara*</label>
                <input type="text" id="shipCountry" v-model="shippingAddress.country" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5" >
              </div>
            </div>
          </div>

          <div class="bg-white dark:bg-white rounded-lg shadow-md p-6 mb-6">
            <h2 class="text-xl font-semibold text-gray-700 dark:text-gray-700 mb-4">Alamat Penagihan</h2>
            <div class="flex items-center mb-4">
              <input id="sameAsShipping" type="checkbox" v-model="sameAsShipping" class="h-4 w-4 text-blue-600 border-gray-300 rounded focus:ring-blue-500">
              <label for="sameAsShipping" class="ml-2 block text-sm text-gray-900 dark:text-gray-900">Sama dengan alamat pengiriman</label>
            </div>
            <div v-if="!sameAsShipping" class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label for="billFullName" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nama Lengkap*</label>
                <input type="text" id="billFullName" v-model="billingAddress.fullName" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
              <div>
                <label for="billPhone" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nomor Telepon*</label>
                <input type="tel" id="billPhone" v-model="billingAddress.phone" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
              </div>
              <div class="md:col-span-2">
                <label for="billAddress1" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Alamat Lengkap*</label>
                <textarea id="billAddress1" v-model="billingAddress.address1" rows="3" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5"></textarea>
              </div>
              </div>
          </div>

          <div class="bg-white dark:bg-white rounded-lg shadow-md p-6 mb-6">
            <h2 class="text-xl font-semibold text-gray-700 dark:text-gray-700 mb-4">Metode Pembayaran</h2>
            <div class="space-y-4">
              <div>
                <label class="flex items-center p-3 rounded-lg border dark:border-gray-700 hover:bg-gray-50 dark:hover:bg-gray-700/50 cursor-pointer" :class="{'ring-2 ring-blue-500 border-blue-500 dark:border-blue-400': paymentMethod === 'bankTransfer'}">
                  <input type="radio" name="paymentMethod" value="bankTransfer" v-model="paymentMethod" class="h-4 w-4 text-blue-600 border-gray-300 focus:ring-blue-500">
                  <span class="ml-3 text-sm font-medium text-gray-700 dark:text-gray-700">Bank Transfer</span>
                </label>
              </div>
              <div>
                <label class="flex items-center p-3 rounded-lg border dark:border-gray-700 hover:bg-gray-50 dark:hover:bg-gray-700/50 cursor-pointer" :class="{'ring-2 ring-blue-500 border-blue-500 dark:border-blue-400': paymentMethod === 'creditCard'}">
                  <input type="radio" name="paymentMethod" value="creditCard" v-model="paymentMethod" class="h-4 w-4 text-blue-600 border-gray-300 focus:ring-blue-500">
                  <span class="ml-3 text-sm font-medium text-gray-700 dark:text-gray-700">Kartu Kredit</span>
                </label>
              </div>
               <div v-if="paymentMethod === 'creditCard'" class="mt-4 grid grid-cols-1 md:grid-cols-2 gap-4 border-t dark:border-gray-700 pt-4">
                    <div>
                        <label for="ccName" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nama Pemegang Kartu*</label>
                        <input type="text" id="ccName" v-model="creditCardInfo.cardHolderName" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
                    </div>
                    <div>
                        <label for="ccNumber" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nomor Kartu*</label>
                        <input type="text" id="ccNumber" v-model="creditCardInfo.cardNumber" placeholder="xxxx xxxx xxxx xxxx" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
                    </div>
                    <div>
                        <label for="ccExpiry" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Tanggal Kadaluarsa (MM/YY)*</label>
                        <input type="text" id="ccExpiry" v-model="creditCardInfo.expiryDate" placeholder="MM/YY" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
                    </div>
                    <div>
                        <label for="ccCvv" class="block text-sm font-medium text-gray-700 dark:text-gray-700">CVV*</label>
                        <input type="text" id="ccCvv" v-model="creditCardInfo.cvv" placeholder="123" required class="mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5">
                    </div>
                </div>
              <div>
                <label class="flex items-center p-3 rounded-lg border dark:border-gray-700 hover:bg-gray-50 dark:hover:bg-gray-700/50 cursor-pointer" :class="{'ring-2 ring-blue-500 border-blue-500 dark:border-blue-400': paymentMethod === 'eWallet'}">
                    <input type="radio" name="paymentMethod" value="eWallet" v-model="paymentMethod" class="h-4 w-4 text-blue-600 border-gray-300 focus:ring-blue-500">
                    <span class="ml-3 text-sm font-medium text-gray-700 dark:text-gray-700">E-Wallet (GoPay, OVO, Dana)</span>
                </label>
              </div>
              </div>
          </div>
          <button
                @click="placeOrder"
                class="w-full mt-6 px-6 py-3 bg-[#0E2B4E] hover:bg-green-700 text-white font-semibold rounded-lg shadow-md transition-colors duration-200 disabled:opacity-50"
                :disabled="cartItems.length === 0"
              >
                Buat Pesanan & Bayar
              </button>
        </div>

        <div class="lg:w-1/3 mt-8 lg:mt-0">
          <div class="bg-white dark:bg-white rounded-lg shadow-md p-6 sticky top-24">
            <h2 class="text-xl font-semibold text-gray-700 dark:text-gray-700 mb-6 border-b dark:border-gray-700 pb-4">
              Ringkasan Pesanan
            </h2>
            <div class="space-y-3 mb-6 max-h-72 overflow-y-auto pr-2">
                <div v-for="item in cartItems" :key="item.id" class="flex justify-between items-start py-2 border-b border-gray-100 dark:border-gray-700/50 last:border-b-0">
                    <div class="flex items-start">
                        <img :src="item.image" :alt="item.name" class="w-12 h-12 object-cover rounded-md mr-3 flex-shrink-0">
                        <div>
                            <p class="text-sm font-medium text-gray-800 dark:text-gray-800 leading-tight">{{ item.name }}</p>
                            <p class="text-xs text-gray-500 dark:text-gray-500">Qty: {{ item.quantity }}</p>
                        </div>
                    </div>
                    <p class="text-sm font-semibold text-gray-700 dark:text-gray-700 whitespace-nowrap">{{ formatCurrency(item.price * item.quantity) }}</p>
                </div>
            </div>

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
                @click="backToCart"
                class="w-full mt-4 px-6 py-2 bg-[#0E2B4E] hover:bg-gray-100 dark:hover:bg-gray-700 text-white dark:text-white text-sm font-medium rounded-lg border border-blue-600 dark:border-blue-400 transition-colors duration-200"
              >
                &laquo; Kembali ke Keranjang
              </button>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>

<style scoped>
.sticky {
  position: -webkit-sticky; /* Safari */
  position: sticky;
}
.top-24 {
  top: 6rem; /* Sesuaikan dengan tinggi header Anda jika ada header fixed */
}
/* Styling untuk input form agar konsisten */
input[type="text"],
input[type="email"],
input[type="tel"],
select,
textarea {
  @apply mt-1 block w-full rounded-md border-gray-300 dark:border-gray-600 shadow-sm focus:border-blue-500 focus:ring-blue-500 sm:text-sm dark:text-gray-200 p-2.5;
}
label.flex { /* ensure full width clickable area for radio options */
    width: 100%;
}
</style>