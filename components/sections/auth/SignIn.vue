<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router'; // Untuk pengalihan halaman

// --- State untuk Tipe Login ---
type LoginMethod = 'email' | 'whatsapp';
const loginMethod = ref<LoginMethod>('email'); // Default login dengan email

// --- State untuk Form Login ---
const identifier = ref(''); // Variabel ini akan menampung email ATAU nomor WhatsApp
const password = ref('');
const rememberMe = ref(false); // Opsi "Ingat Saya"

// --- State untuk UI & Notifikasi ---
const isLoading = ref(false);
const showSuccessNotification = ref(false);
const notificationMessage = ref('');
const showErrorNotification = ref(false);
const errorMessage = ref('');

// --- State untuk Error Handling ---
const errors = ref<{ [key: string]: string }>({});
const router = useRouter();

// --- Computed property untuk placeholder dan label input ---
const identifierPlaceholder = computed(() => {
  return loginMethod.value === 'email' ? 'cth: email@anda.com' : 'cth: 081234567890';
});
const identifierLabel = computed(() => {
  return loginMethod.value === 'email' ? 'Email' : 'No. WhatsApp';
});

// --- Validasi Form ---
const validateForm = (): boolean => {
  errors.value = {}; // Reset errors

  // Validasi 'identifier' berdasarkan metode login yang dipilih
  if (!identifier.value.trim()) {
    errors.value.identifier = `${identifierLabel.value} wajib diisi.`;
  } else if (loginMethod.value === 'email' && !/^\S+@\S+\.\S+$/.test(identifier.value)) {
    errors.value.identifier = "Format email tidak valid.";
  } else if (loginMethod.value === 'whatsapp' && !/^\+?[0-9\s-]{7,15}$/.test(identifier.value)) {
    errors.value.identifier = "Format nomor WhatsApp tidak valid.";
  }

  if (!password.value) {
    errors.value.password = "Password wajib diisi.";
  }
  
  return Object.keys(errors.value).length === 0;
};

// --- Handle Form Submit dengan API call ---
const handleSubmit = async () => {
  if (!validateForm()) {
    return;
  }

  // Karena API hanya mendukung email, beri peringatan jika metode lain dipilih
  if (loginMethod.value !== 'email') {
    errorMessage.value = 'Metode login dengan No. WhatsApp belum didukung saat ini.';
    showErrorNotification.value = true;
    setTimeout(() => { showErrorNotification.value = false; }, 3000);
    return;
  }

  isLoading.value = true;
  showErrorNotification.value = false;

  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
      body: JSON.stringify({
        email: identifier.value, // Mengirim nilai dari 'identifier' sebagai 'email'
        password: password.value,
      }),
    });

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.message || 'Login gagal. Periksa kembali email dan password Anda.');
    }

    const token = data.data.token; // Asumsi API mengembalikan token di field 'token'

    if (!token) {
      // Kasus jika login sukses tapi API tidak mengirim token
      throw new Error('Login berhasil, namun otentikasi gagal didapatkan.');
    }

    // Simpan token ke localStorage
    localStorage.setItem('authToken', token);

    // Handle Sukses
    notificationMessage.value = 'Login berhasil! Anda akan dialihkan...';
    showSuccessNotification.value = true;
    
    setTimeout(() => {
      showSuccessNotification.value = false;
      window.location.href = "/";
    }, 2000);

  } catch (error: any) {
    // Handle Error
    console.error('Login API error:', error);
    errorMessage.value = 'Email atau password Anda salah. Harap cek kembali dengan benar';
    showErrorNotification.value = true;
    setTimeout(() => {
      showErrorNotification.value = false;
    }, 3000);
  } finally {
    isLoading.value = false;
  }
};

onMounted(() => {
  // Kode ini hanya berjalan di sisi klien (browser)
  const existingToken = localStorage.getItem('authToken');

  if (existingToken) {
    console.log('Token sudah ada, mengalihkan ke halaman profil...');
    // Jika token sudah ada, langsung alihkan ke halaman profil
    // Pengguna tidak perlu melihat form login lagi
    router.push('/profil');
  }
});
// --- Fungsi untuk mengganti metode login ---
const setLoginMethod = (method: LoginMethod) => {
  loginMethod.value = method;
  identifier.value = ''; // Reset input
  errors.value = {}; // Reset error
};
</script>

<template>
  <div v-if="showSuccessNotification" class="fixed top-5 right-5 bg-green-500 text-white py-3 px-6 rounded-lg shadow-lg z-[160] ...">
    {{ notificationMessage }}
  </div>
  <div v-if="showErrorNotification" class="fixed top-5 right-5 bg-red-500 text-white py-3 px-6 rounded-lg shadow-lg z-[160] ...">
    {{ errorMessage }}
  </div>

  <section class="py-8 md:py-8 bg-gray-100 dark:bg-gray-100 flex items-center justify-center">
    <AtomsContainer class="w-full">
      <div class="max-w-4xl mx-auto bg-white dark:bg-white rounded-xl shadow-2xl overflow-hidden">
        <div class="md:grid md:grid-cols-2">
          <div class="hidden md:flex md:items-center md:justify-center bg-[#0E2B4E]">
            <img src="/images/log-in.png" alt="Ilustrasi Login" class="w-3/5 h-auto object-contain" />
          </div>

          <div class="p-8 md:p-10">
            <div class="text-center md:text-left mb-8">
              <h2 class="text-2xl md:text-3xl font-bold text-gray-800 dark:text-gray-800">Masuk ke Akun Anda</h2>
              <p class="text-gray-600 dark:text-gray-600 mt-2">Belum punya akun? 
                <NuxtLink to="/daftar" class="text-[#0E2B4E] dark:text-[#0E2B4E] hover:underline font-medium">Daftar di sini</NuxtLink>
              </p>
            </div>

            <div class="mb-6 flex border border-gray-300 dark:border-gray-300 rounded-lg overflow-hidden">
              <button 
                @click="setLoginMethod('email')" 
                :class="[
                  'flex-1 py-2.5 px-4 text-sm font-medium focus:outline-none transition-colors',
                  loginMethod === 'email' ? 'bg-[#0E2B4E] text-white' : 'bg-white dark:bg-white text-gray-700 dark:text-gray-700 hover:bg-gray-50 dark:hover:bg-gray-50'
                ]">
                Email
              </button>
              <button 
                @click="setLoginMethod('whatsapp')" 
                :class="[
                  'flex-1 py-2.5 px-4 text-sm font-medium focus:outline-none transition-colors border-l border-gray-300 dark:border-gray-600',
                  loginMethod === 'whatsapp' ? 'bg-[#0E2B4E] text-white' : 'bg-white dark:bg-white text-gray-700 dark:text-gray-700 hover:bg-gray-50 dark:hover:bg-gray-50'
                ]">
                No. WhatsApp
              </button>
            </div>

            <form @submit.prevent="handleSubmit" class="space-y-5">
              <div>
                <label for="identifier" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">{{ identifierLabel }}</label>
                <input 
                  type="text" 
                  id="identifier" 
                  v-model="identifier" 
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 bg-white dark:bg-white dark:border-gray-300 text-gray-800 dark:text-gray-800 transition-colors"
                  :class="errors.identifier ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'" 
                  :placeholder="identifierPlaceholder" 
                />
                <p v-if="errors.identifier" class="text-red-500 text-xs mt-1">{{ errors.identifier }}</p>
              </div>
              
              <div>
                <div class="flex justify-between items-center mb-1">
                  <label for="password" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Password</label>
                  <NuxtLink to="/" class="text-xs text-[#0E2B4E] dark:text-[#0E2B4E] hover:underline">Lupa Password?</NuxtLink>
                </div>
                <input 
                  type="password" 
                  id="password" 
                  v-model="password" 
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 bg-white dark:bg-white dark:border-gray-300 text-gray-800 dark:text-gray-800 transition-colors" 
                  :class="errors.password ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'" 
                  placeholder="Masukkan password Anda" 
                />
                <p v-if="errors.password" class="text-red-500 text-xs mt-1">{{ errors.password }}</p>
              </div>
              
              <div class="flex items-center justify-between">
                <div class="flex items-center">
                   <input id="rememberMe" type="checkbox" v-model="rememberMe" class="focus:ring-blue-500 h-4 w-4 text-blue-600 border-gray-300 rounded" />
                   <label for="rememberMe" class="ml-2 block text-sm text-gray-700 dark:text-gray-700">Ingat Saya</label>
                </div>
              </div>

              <div>
                <button 
                  type="submit" 
                  :disabled="isLoading"
                  class="w-full bg-[#0E2B4E] text-white font-semibold py-3 px-4 rounded-lg shadow-md transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 disabled:bg-gray-400 disabled:cursor-not-allowed"
                >
                  {{ isLoading ? 'Memproses...' : 'Masuk' }}
                </button>
              </div>
            </form>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>
<style scoped>
  /* Gaya spesifik untuk halaman Login jika diperlukan */
  /* Animasi untuk notifikasi (opsional) */
  .fixed.top-5.right-5 {
    /* animation: slideInFromRight 0.5s ease-out forwards; */
    /* Animasi bisa diaktifkan jika suka */
  }

  @keyframes slideInFromRight {
    from {
      transform: translateX(100%);
      opacity: 0;
    }

    to {
      transform: translateX(0);
      opacity: 1;
    }
  }
</style>