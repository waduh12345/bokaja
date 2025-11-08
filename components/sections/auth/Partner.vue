<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router'; // Untuk pengalihan halaman

// --- State untuk Form Pendaftaran ---
const fullName = ref('');
const email = ref('');
const whatsappNumber = ref('');
const agreeToTerms = ref(false);

// State untuk field baru yang ditambahkan
const propertyName = ref('');
const propertyLocation = ref('');
const propertyNumberOfBedrooms = ref('');
const howYouHeard = ref(''); // State untuk dropdown

// --- State untuk UI/UX ---
const isTermsModalOpen = ref(false);
const showSuccessNotification = ref(false);
const notificationMessage = ref('');
const isLoading = ref(false);
const showErrorNotification = ref(false);
const errorMessage = ref('');

// --- State untuk Error Handling ---
const errors = ref<{ [key: string]: string }>({});

const router = useRouter();

// Opsi untuk dropdown
const hearAboutOptions = [
  'Media Sosial (Instagram, Facebook, TikTok)',
  'Rekomendasi Teman / Keluarga',
  'Pencarian Google',
  'Iklan Online',
  'Lainnya'
];

// --- Validasi Form ---
const validateForm = (): boolean => {
  errors.value = {}; // Reset errors

  if (!fullName.value.trim()) errors.value.fullName = "Nama lengkap wajib diisi.";
  if (!email.value.trim()) {
    errors.value.email = "Email wajib diisi.";
  } else if (!/^\S+@\S+\.\S+$/.test(email.value)) {
    errors.value.email = "Format email tidak valid.";
  }
  if (!whatsappNumber.value.trim()) errors.value.whatsappNumber = "Nomor WhatsApp wajib diisi.";

  // Validasi untuk field properti
  if (!propertyName.value.trim()) errors.value.propertyName = "Nama properti wajib diisi.";
  if (!propertyLocation.value.trim()) errors.value.propertyLocation = "Lokasi properti wajib diisi.";
  // if (!propertyNumberOfBedrooms.value.trim()) errors.value.propertyNumberOfBedrooms = "Jumlah kamar wajib diisi.";
  if (!howYouHeard.value) errors.value.howYouHeard = "Mohon pilih salah satu sumber informasi.";
  
  if (!agreeToTerms.value) errors.value.agreeToTerms = "Anda harus menyetujui Syarat & Ketentuan.";

  return Object.keys(errors.value).length === 0;
};

const resetForm = () => {
  fullName.value = '';
  email.value = '';
  whatsappNumber.value = '';
  agreeToTerms.value = false;
  propertyName.value = '';
  propertyLocation.value = '';
  propertyNumberOfBedrooms.value = '';
  howYouHeard.value = '';
  errors.value = {}; // Clear any validation errors as well
  showSuccessNotification.value = false; // Hide notifications
  showErrorNotification.value = false; // Hide notifications
  notificationMessage.value = '';
  errorMessage.value = '';
  isLoading.value = false;
};
// --- Handle Submit Form ---
const handleSubmit = async () => {
  if (!validateForm()) return;

  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/register', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
      body: JSON.stringify({
        as: 'agent',
        name: fullName.value,
        email: email.value,
        phone: whatsappNumber.value,
        address: '',
        password: whatsappNumber.value,
        password_confirmation: whatsappNumber.value,
        property_name: propertyName.value,
        property_location: propertyLocation.value,
        property_capacity: 1,
        property_rooms: 1,
        source_of_discovery: howYouHeard.value,
      }),
    });

    const data = await response.json();
    const responseLogin = await fetch('https://cms.bookaja.com/api/v1/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      },
      body: JSON.stringify({
        email: email.value, // Mengirim nilai dari 'identifier' sebagai 'email'
        password: whatsappNumber.value,
      }),
    });

    const dataLogin = await responseLogin.json();
    const token = dataLogin.data.token;

    const responsePayment = await fetch('https://cms.bookaja.com/api/v1/profile/agent-verification-payment', {
      method: 'GET',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json',
        'Authorization': `Bearer ${token}`
      },
    });

    const dataPayment = await responsePayment.json();
   
    // Handle Sukses
    notificationMessage.value = 'Pendaftaran berhasil! Anda akan dialihkan...';
    showSuccessNotification.value = true;
    setTimeout(() => {
      showSuccessNotification.value = false;
      resetForm();
      window.open(dataPayment.data[0].payment_link, '_blank');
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
  
  // console.log('Data Pendaftaran:', {
  //   fullName: fullName.value,
  //   email: email.value,
  //   whatsappNumber: whatsappNumber.value,
  //   propertyName: propertyName.value,
  //   propertyLocation: propertyLocation.value,
  //   propertyNumberOfBedrooms: propertyNumberOfBedrooms.value,
  //   howYouHeard: howYouHeard.value,
  // });

  await new Promise(resolve => setTimeout(resolve, 1000));
  notificationMessage.value = 'Pendaftaran berhasil! Silahkan melakukan pembayaran..';
  showSuccessNotification.value = true;

  setTimeout(() => {
    showSuccessNotification.value = false;
    router.push('/'); // Redirect ke halaman login
  }, 3000);
};

// --- Fungsi Modal ---
const openTermsModal = () => isTermsModalOpen.value = true;
const closeTermsModal = () => isTermsModalOpen.value = false;

</script>

<template>
  <div v-if="showSuccessNotification" class="fixed top-5 right-5 bg-green-500 text-white py-3 px-6 rounded-lg shadow-lg z-[160] ...">...</div>
  <div v-if="isTermsModalOpen" class="fixed inset-0 z-[150] bg-black bg-opacity-60 ..." @click.self="closeTermsModal">...</div>

  <section class="py-8 md:py-8 bg-gray-100 dark:bg-gray-100 min-h-screen flex items-center justify-center">
    <AtomsContainer class="w-full">
      <div class="max-w-4xl mx-auto bg-white dark:bg-white rounded-xl shadow-2xl overflow-hidden">
        <div class="md:grid md:grid-cols-2">
           <div class="hidden md:block bg-sky-50 dark:bg-sky-50">
            <img 
                src="https://storage.googleapis.com/kz-stg-image-bucket/property-acquisition-form.jpg" 
                alt="Ilustrasi Bergabung dengan BOOKAJA" 
                class="w-full h-full object-cover"
            />
        </div>

          <div class="p-6 md:p-8">
            <div class="text-center md:text-left mb-6">
              <h2 class="text-2xl md:text-3xl font-bold text-gray-800 dark:text-gray-800">Join di BOOKAJA</h2>
            </div>

            <form @submit.prevent="handleSubmit" class="space-y-4">
              <div>
                <label for="fullName" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Nama Lengkap</label>
                <input type="text" id="fullName" v-model="fullName" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.fullName ? 'border-red-500 ...' : 'border-gray-300 ...'" placeholder="Masukkan nama lengkap Anda" />
                <p v-if="errors.fullName" class="text-red-500 text-xs mt-1">{{ errors.fullName }}</p>
              </div>
              <div>
                <label for="email" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Email</label>
                <input type="email" id="email" v-model="email" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.email ? 'border-red-500 ...' : 'border-gray-300 ...'" placeholder="cth: email@anda.com" />
                <p v-if="errors.email" class="text-red-500 text-xs mt-1">{{ errors.email }}</p>
              </div>
              <div>
                <label for="whatsappNumber" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">No. WhatsApp</label>
                <input type="tel" id="whatsappNumber" v-model="whatsappNumber" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.whatsappNumber ? 'border-red-500 ...' : 'border-gray-300 ...'" placeholder="cth: 081234567890" />
                <p v-if="errors.whatsappNumber" class="text-red-500 text-xs mt-1">{{ errors.whatsappNumber }}</p>
              </div>

              <div class="pt-3 border-t border-gray-200 dark:border-gray-700">
                <h4 class="text-lg font-semibold text-gray-800 dark:text-gray-800">Informasi Properti</h4>
              </div>
              
              <div>
                <label for="propertyName" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Nama Villa / Apartemen</label>
                <input type="text" id="propertyName" v-model="propertyName" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.propertyName ? 'border-red-500 ...' : 'border-gray-300 ...'" placeholder="Masukkan nama properti" />
                <p v-if="errors.propertyName" class="text-red-500 text-xs mt-1">{{ errors.propertyName }}</p>
              </div>
              <div>
                <label for="propertyLocation" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Lokasi Properti</label>
                <input type="text" id="propertyLocation" v-model="propertyLocation" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.propertyLocation ? 'border-red-500 ...' : 'border-gray-300 ...'" placeholder="cth: Jakarta Selatan, Setiabudi" />
                <p v-if="errors.propertyLocation" class="text-red-500 text-xs mt-1">{{ errors.propertyLocation }}</p>
              </div>
              <div>
                <label for="propertyNumberOfBedrooms" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Jumlah Kamar</label>
                <input type="number" id="propertyNumberOfBedrooms" v-model="propertyNumberOfBedrooms" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.propertyNumberOfBedrooms ? 'border-red-500 ...' : 'border-gray-300 ...'" placeholder="Masukkan jumlah kamar" />
                <p v-if="errors.propertyNumberOfBedrooms" class="text-red-500 text-xs mt-1">{{ errors.propertyNumberOfBedrooms }}</p>
              </div>
              
              <div>
                <label for="howYouHeard" class="block text-sm font-medium text-gray-700 dark:text-gray-700 mb-1">Dari mana Anda mengetahui kami?</label>
                <select id="howYouHeard" v-model="howYouHeard" class="w-full px-4 py-2.5 border rounded-lg ..." :class="errors.howYouHeard ? 'border-red-500 ...' : 'border-gray-300 ...'">
                  <option disabled value="">-- Pilih Sumber Informasi --</option>
                  <option v-for="option in hearAboutOptions" :key="option" :value="option">{{ option }}</option>
                </select>
                <p v-if="errors.howYouHeard" class="text-red-500 text-xs mt-1">{{ errors.howYouHeard }}</p>
              </div>

              <div class="flex items-start pt-2">
                <div class="flex items-center h-5">
                  <input id="agreeToTerms" type="checkbox" v-model="agreeToTerms" class="focus:ring-blue-500 h-4 w-4 ..."/>
                </div>
                <div class="ml-3 text-sm">
                  <label for="agreeToTerms" class="font-medium text-gray-700 dark:text-gray-700">Saya setuju dengan </label>
                  <button type="button" @click="openTermsModal" class="text-[#0E2B4E] dark:text-[#0E2B4E] hover:underline font-bold">Syarat & Ketentuan</button>
                  <p v-if="errors.agreeToTerms" class="text-red-500 text-xs mt-1">{{ errors.agreeToTerms }}</p>
                </div>
              </div>

              <div>
                <button type="submit" class="w-full bg-[#0E2B4E] hover:bg-opacity-80 text-white font-semibold py-3 px-4 rounded-lg ...">Daftar Akun</button>
              </div>
              <div class="ml-3 text-sm text-center">
                  <a
                    type="button"
                    href="https://cms.bookaja.com/login"
                    class="text-[#0E2B4E] hover:underline dark:text-[#0E2B4E] font-bold text-center"
                  >
                    Anda sudah punya akun sebagai pemilik properti? 
                  </a>
                </div>
            </form>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>