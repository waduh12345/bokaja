<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router'; // Untuk pengalihan halaman
// import { useHead } from '#app'; // Jika perlu mengatur head untuk halaman ini

// --- State untuk Form Pendaftaran ---
const fullName = ref('');
const email = ref('');
const whatsappNumber = ref('');
const password = ref('');
const confirmPassword = ref('');
const agreeToTerms = ref(false);

// --- State untuk Modal Syarat & Ketentuan ---
const isTermsModalOpen = ref(false);

// --- State untuk UI & Notifikasi ---
const isLoading = ref(false);
const showSuccessNotification = ref(false);
const notificationMessage = ref('');
const showErrorNotification = ref(false);
const errorMessage = ref('');


// --- State untuk Error Handling ---
const errors = ref<{ [key: string]: string }>({});

const router = useRouter();

// --- Validasi Form ---
const validateForm = (): boolean => {
  errors.value = {}; // Reset errors

  if (!fullName.value.trim()) {
    errors.value.fullName = "Nama lengkap wajib diisi.";
  }
  if (!email.value.trim()) {
    errors.value.email = "Email wajib diisi.";
  } else if (!/^\S+@\S+\.\S+$/.test(email.value)) {
    errors.value.email = "Format email tidak valid.";
  }
  if (!whatsappNumber.value.trim()) {
    errors.value.whatsappNumber = "Nomor WhatsApp wajib diisi.";
  } else if (!/^\+?[0-9\s-]{7,15}$/.test(whatsappNumber.value)) { // Regex sederhana untuk nomor telepon
    errors.value.whatsappNumber = "Format nomor WhatsApp tidak valid.";
  }
  if (!password.value) {
    errors.value.password = "Password wajib diisi.";
  } else if (password.value.length < 8) {
    errors.value.password = "Password minimal 8 karakter.";
  }
  if (!confirmPassword.value) {
    errors.value.confirmPassword = "Konfirmasi password wajib diisi.";
  } else if (password.value !== confirmPassword.value) {
    errors.value.confirmPassword = "Password dan konfirmasi password tidak cocok.";
  }
  if (!agreeToTerms.value) {
    errors.value.agreeToTerms = "Anda harus menyetujui Syarat & Ketentuan.";
  }

  return Object.keys(errors.value).length === 0;
};

// --- Handle Submit Form ---
const handleSubmit = async () => {
  if (!validateForm()) {
    return;
  }
  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/register', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
      body: JSON.stringify({
        as: 'customer',
        name: fullName.value,
        email: email.value,
        phone: whatsappNumber.value,
        address: '',
        password: password.value,
        password_confirmation: confirmPassword.value,
      }),
    });

    const data = await response.json();

    if (!response.ok) {
      throw new Error(data.message || 'Login gagal. Periksa kembali email dan password Anda.');
    }
    // Handle Sukses
    notificationMessage.value = 'Pendaftaran berhasil! Anda akan dialihkan...';
    showSuccessNotification.value = true;
    
    setTimeout(() => {
      showSuccessNotification.value = false;
      router.push('/sign-in'); // Redirect ke halaman profil
    }, 2000);

  } catch (error: any) {
    // Handle Error
    console.error('Login API error:', error);
    errorMessage.value = error.message || 'Terjadi kesalahan. Silakan coba lagi.';
    showErrorNotification.value = true;
    setTimeout(() => {
      showErrorNotification.value = false;
    }, 3000);
  } finally {
    isLoading.value = false;
  }

  // Simulasi panggilan API berhasil
  await new Promise(resolve => setTimeout(resolve, 1000));

  notificationMessage.value = 'Pendaftaran berhasil! Anda akan dialihkan ke halaman login.';
  showSuccessNotification.value = true;

  // Tunggu beberapa detik sebelum mengalihkan
  setTimeout(() => {
    showSuccessNotification.value = false;
    router.push('/sign-in'); // Ganti dengan path halaman login Anda
  }, 3000);
};

// --- Fungsi Modal ---
const openTermsModal = () => {
  isTermsModalOpen.value = true;
};
const closeTermsModal = () => {
  isTermsModalOpen.value = false;
};

onMounted(() => {
  const existingToken = localStorage.getItem('authToken');
  if (existingToken) {
    console.log('Token sudah ada, mengalihkan ke halaman profil...');
    router.push('/profil');
  }
});

</script>

<template>
  <div
    v-if="showSuccessNotification"
    class="fixed top-5 right-5 bg-green-500 text-white py-3 px-6 rounded-lg shadow-lg z-[160] transition-opacity duration-300"
    :class="showSuccessNotification ? 'opacity-100' : 'opacity-0'"
  >
    {{ notificationMessage }}
  </div>

  <div
    v-if="isTermsModalOpen"
    class="fixed inset-0 z-[150] bg-black bg-opacity-60 flex items-center justify-center p-4 transition-opacity duration-300"
    :class="isTermsModalOpen ? 'opacity-100' : 'opacity-0 pointer-events-none'"
    @click.self="closeTermsModal" 
  >
    <div class="bg-white dark:bg-white p-6 md:p-8 rounded-xl shadow-2xl max-w-2xl w-full max-h-[80vh] overflow-y-auto" @click.stop>
      <div class="flex justify-between items-center mb-4">
        <h3 class="text-xl md:text-2xl font-semibold text-gray-800 dark:text-gray-800">Syarat & Ketentuan</h3>
        <button @click="closeTermsModal" class="text-gray-500 hover:text-gray-700 dark:text-gray-400 dark:hover:text-gray-200 p-1 rounded-full hover:bg-gray-100 dark:hover:bg-gray-700">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" stroke-width="2">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div class="prose prose-sm dark:prose-invert max-w-none text-gray-700 dark:text-gray-700">
        <p>Harap baca Syarat & Ketentuan ini dengan saksama sebelum menggunakan Layanan Kami.</p>
        <h4>1. Penerimaan Persyaratan</h4>
        <p>Dengan mengakses atau menggunakan Layanan, Anda setuju untuk terikat oleh Syarat & Ketentuan ini. Jika Anda tidak setuju dengan bagian mana pun dari persyaratan ini, maka Anda tidak dapat mengakses Layanan.</p>
        <h4>2. Akun Pengguna</h4>
        <p>Saat Anda membuat akun dengan Kami, Anda harus memberi Kami informasi yang akurat, lengkap, dan terkini setiap saat. Kegagalan untuk melakukannya merupakan pelanggaran terhadap Persyaratan, yang dapat mengakibatkan penghentian segera akun Anda di Layanan Kami.</p>
        <p>Anda bertanggung jawab untuk menjaga kerahasiaan kata sandi yang Anda gunakan untuk mengakses Layanan dan untuk setiap aktivitas atau tindakan di bawah kata sandi Anda, baik kata sandi Anda dengan Layanan Kami atau layanan pihak ketiga.</p>
        <h4>3. Pembatasan Tanggung Jawab</h4>
        <p>Dalam keadaan apa pun Kreasika Digital, maupun direktur, karyawan, mitra, agen, pemasok, atau afiliasinya, tidak akan bertanggung jawab atas segala kerugian tidak langsung, insidental, khusus, konsekuensial atau hukuman, termasuk tanpa batasan, kehilangan keuntungan, data, penggunaan, niat baik, atau kerugian tidak berwujud lainnya, yang diakibatkan oleh (i) akses Anda ke atau penggunaan atau ketidakmampuan untuk mengakses atau menggunakan Layanan; (ii) setiap perilaku atau konten pihak ketiga mana pun pada Layanan; (iii) setiap konten yang diperoleh dari Layanan; dan (iv) akses, penggunaan, atau perubahan yang tidak sah pada transmisi atau konten Anda, baik berdasarkan garansi, kontrak, kesalahan (termasuk kelalaian) atau teori hukum lainnya, baik Kami telah diberitahu tentang kemungkinan kerusakan tersebut atau tidak, dan bahkan jika solusi yang ditetapkan di sini ditemukan telah gagal dari tujuan esensialnya.</p>
        <p class="mt-4">Dengan mencentang kotak persetujuan, Anda mengonfirmasi bahwa Anda telah membaca, memahami, dan menyetujui Syarat & Ketentuan ini.</p>
      </div>
      <div class="mt-6 text-right">
        <button
          @click="closeTermsModal"
          class="px-6 py-2 bg-[#0E2B4E] text-white rounded-lg hover:bg-[#0E2B4E] transition-colors"
        >
          Saya Mengerti
        </button>
      </div>
    </div>
  </div>


  <section class="py-8 md:py-8 bg-gray-100 dark:bg-gray-100 flex items-center justify-center">
    <AtomsContainer class="w-full">
      <div class="max-w-4xl mx-auto bg-white dark:bg-white rounded-xl shadow-2xl overflow-hidden">
        <div class="md:grid md:grid-cols-2">
          <div class="hidden md:flex md:items-center md:justify-center bg-[#0E2B4E] dark:bg-[#0E2B4E]">
            <img 
              src="/images/sign-up.png" 
              alt="Ilustrasi Login Kreasika Digital" 
              class="w-3/5 h-auto object-contain rounded-lg"
            />
          </div>

          <div class="p-8 md:p-10 dark:md:border-gray-700">
            <div class="text-center md:text-left mb-8">
              <h2 class="text-2xl md:text-3xl font-bold text-gray-800 dark:text-gray-800">Buat Akun Baru</h2>
              <p class="text-gray-600 dark:text-gray-600 mt-2">Sudah punya akun? 
                <NuxtLink to="/sign-in" class="text-[#0E2B4E] hover:underline dark:text-[#0E2B4E] font-medium">Masuk di sini</NuxtLink>
              </p>
            </div>

            <form @submit.prevent="handleSubmit" class="space-y-5">
              <div>
                <label for="fullName" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Nama Lengkap</label>
                <input
                  type="text"
                  id="fullName"
                  v-model="fullName"
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 dark:bg-white dark:border-gray-600 text-[#0E2B4E] dark:text-[#0E2B4E] transition-colors"
                  :class="errors.fullName ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'"
                  placeholder="Masukkan nama lengkap Anda"
                />
                <p v-if="errors.fullName" class="text-red-500 text-xs mt-1">{{ errors.fullName }}</p>
              </div>

              <div>
                <label for="email" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Email</label>
                <input
                  type="email"
                  id="email"
                  v-model="email"
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 dark:bg-white dark:border-gray-600 text-[#0E2B4E]dark:text-[#0E2B4E] transition-colors"
                  :class="errors.email ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'"
                  placeholder="cth: email@anda.com"
                />
                <p v-if="errors.email" class="text-red-500 text-xs mt-1">{{ errors.email }}</p>
              </div>

              <div>
                <label for="whatsappNumber" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">No. WhatsApp</label>
                <input
                  type="tel"
                  id="whatsappNumber"
                  v-model="whatsappNumber"
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 dark:bg-white dark:border-gray-600 text-[#0E2B4E] dark:text-[#0E2B4E] transition-colors"
                  :class="errors.whatsappNumber ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'"
                  placeholder="cth: 081234567890"
                />
                <p v-if="errors.whatsappNumber" class="text-red-500 text-xs mt-1">{{ errors.whatsappNumber }}</p>
              </div>

              <div>
                <label for="password" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Password</label>
                <input
                  type="password"
                  id="password"
                  v-model="password"
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 dark:bg-white dark:border-gray-600 text-[#0E2B4E] dark:text-[#0E2B4E] transition-colors"
                  :class="errors.password ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'"
                  placeholder="Minimal 8 karakter"
                />
                <p v-if="errors.password" class="text-red-500 text-xs mt-1">{{ errors.password }}</p>
              </div>

              <div>
                <label for="confirmPassword" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Konfirmasi Password</label>
                <input
                  type="password"
                  id="confirmPassword"
                  v-model="confirmPassword"
                  class="w-full px-4 py-2.5 border rounded-lg focus:ring-2 dark:bg-white dark:border-gray-600 text-[#0E2B4E] dark:text-[#0E2B4E] transition-colors"
                  :class="errors.confirmPassword ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-300 focus:border-blue-400'"
                  placeholder="Ulangi password Anda"
                />
                <p v-if="errors.confirmPassword" class="text-red-500 text-xs mt-1">{{ errors.confirmPassword }}</p>
              </div>

              <div class="flex items-start">
                <div class="flex items-center h-5">
                  <input
                    id="agreeToTerms"
                    type="checkbox"
                    v-model="agreeToTerms"
                    class="focus:ring-blue-500 h-4 w-4 text-blue-600 border-gray-300 rounded dark:bg-white dark:border-gray-600"
                  />
                </div>
                <div class="ml-3 text-sm">
                  <label for="agreeToTerms" class="font-medium text-[#0E2B4E] dark:text-[#0E2B4E]">Saya setuju dengan </label>
                  <button
                    type="button"
                    @click="openTermsModal"
                    class="text-[#0E2B4E] hover:underline dark:text-[#0E2B4E] font-bold"
                  >
                    Syarat & Ketentuan
                  </button>
                  <p v-if="errors.agreeToTerms" class="text-red-500 text-xs mt-1">{{ errors.agreeToTerms }}</p>
                </div>
              </div>

              <div>
                <button 
                  type="submit" 
                  :disabled="isLoading"
                  class="w-full bg-[#0E2B4E] text-white font-semibold py-3 px-4 rounded-lg shadow-md transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2 disabled:bg-gray-400 disabled:cursor-not-allowed"
                >
                  {{ isLoading ? 'Memproses...' : 'Daftar Akun' }}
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
/* Gaya spesifik untuk halaman Daftar jika diperlukan */
.prose {
  /* Anda bisa menambahkan styling kustom untuk konten S&K di sini jika Tailwind Prose tidak cukup */
}

/* Animasi untuk notifikasi (opsional) */
.fixed.top-5.right-5 {
  animation: slideInFromRight 0.5s ease-out forwards;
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
