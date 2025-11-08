<script setup lang="ts">
  import {
    ref,
    computed,
    onMounted
  } from 'vue';
  import {
    useRouter
  } from 'vue-router';
  import {
    getUserData
  } from "@/composables/utils";
  const getUser = ref < any > (null);
  const profileUpdateSuccess = ref(false);
  const profileUpdateError = ref < string | null > (null);
  onMounted(async () => {
    getUser.value = await getUserData();
    const existingToken = localStorage.getItem('authToken');
    if (!existingToken) {
      console.log('Token belum ada, mengalihkan ke halaman sign-in...');
      // Jika token sudah ada, langsung alihkan ke halaman profil
      // Pengguna tidak perlu melihat form login lagi
      router.push('/sign-in');
    }
  });
  // import { useHead } from '#app';
  // --- State untuk Tab Aktif ---
  type ProfileTab = 'akun' | 'gantiPassword';
  const activeTab = ref < ProfileTab > ('akun'); // Tab default yang aktif
  // --- Definisi Item Menu Tab ---
  interface TabMenuItem {
    id: ProfileTab;
    label: string;
    icon ? : string; // Placeholder untuk ikon (misalnya SVG atau kelas ikon)
  }
  const tabMenuItems = ref < TabMenuItem[] > ([{
    id: 'akun',
    label: 'Detail Akun',
    icon: '👤'
  }, {
    id: 'gantiPassword',
    label: 'Ganti Password',
    icon: '🔑'
  }, ]);
  const router = useRouter();
  // --- Fungsi untuk Mengubah Tab Aktif ---
  const setActiveTab = (tabId: ProfileTab) => {
    activeTab.value = tabId;
  };
  // --- State untuk Form Ganti Password (Contoh) ---
  const oldPassword = ref('');
  const newPassword = ref('');
  const confirmNewPassword = ref('');
  const passwordChangeErrors = ref < {
    [key: string]: string
  } > ({});
  const showPasswordChangeSuccess = ref(false);
  const validatePasswordChangeForm = (): boolean => {
    passwordChangeErrors.value = {};
    if (!oldPassword.value) passwordChangeErrors.value.oldPassword = "Password lama wajib diisi.";
    if (!newPassword.value) {
      passwordChangeErrors.value.newPassword = "Password baru wajib diisi.";
    } else if (newPassword.value.length < 8) {
      passwordChangeErrors.value.newPassword = "Password baru minimal 8 karakter.";
    }
    if (newPassword.value !== confirmNewPassword.value) {
      passwordChangeErrors.value.confirmNewPassword = "Konfirmasi password baru tidak cocok.";
    }
    return Object.keys(passwordChangeErrors.value).length === 0;
  }
  const handleChangePassword = async () => {
    if (!validatePasswordChangeForm()) return;
    console.log("Mengganti password...", {
      oldPassword: oldPassword.value,
      newPassword: newPassword.value
    });
    try {
      const token = localStorage.getItem('authToken');
      if (!token) {
        profileUpdateError.value = "Tidak ada token otentikasi. Harap login kembali.";
        router.push('/login'); // Redirect to login if no token
        return;
      }
      const payload = {
        current_password: oldPassword.value,
        password: newPassword.value,
        password_confirmation: confirmNewPassword.value,
        // Add other fields you want to update
      };
      const headers = {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      };
      const response = await fetch('https://cms.bookaja.com/api/v1/profile/password', {
        method: 'PUT', // Still POST because of _method=PUT for Laravel
        headers: headers,
        body: JSON.stringify(payload), // Send the payload as a JSON string in the body
      });
      const responseData = await response.json(); // Parse the JSON response
      if (response.ok) { // `response.ok` checks if the HTTP status is 200-299
        profileUpdateSuccess.value = true;
        setTimeout(() => profileUpdateSuccess.value = false, 3000);
        console.log('Profil berhasil diperbarui:', responseData);
        // Optionally re-fetch user data to ensure UI is up-to-date
        getUser.value = await getUserData();
      } else {
        // Handle API errors based on the responseData
        profileUpdateError.value = responseData.message || 'Gagal memperbarui profil. Silakan coba lagi.';
        console.error('API Error:', responseData);
      }
    } catch (error: any) {
      profileUpdateError.value = error.message || 'Terjadi kesalahan jaringan atau server.';
      console.error('Update Profile Error:', error);
    }
    // Simulasi API call
    await new Promise(resolve => setTimeout(resolve, 1000));
    showPasswordChangeSuccess.value = true;
    oldPassword.value = '';
    newPassword.value = '';
    confirmNewPassword.value = '';
    setTimeout(() => showPasswordChangeSuccess.value = false, 3000);
  };
  const handleProfileUpdate = async () => {
    profileUpdateSuccess.value = false;
    profileUpdateError.value = null;
    if (!getUser.value) {
      profileUpdateError.value = "Data pengguna belum dimuat.";
      return;
    }
    try {
      const token = localStorage.getItem('authToken');
      if (!token) {
        profileUpdateError.value = "Tidak ada token otentikasi. Harap login kembali.";
        router.push('/login'); // Redirect to login if no token
        return;
      }
      const payload = {
        _method: 'PUT', // Required for Laravel's PUT spoofing via POST
        email: getUser.value.email,
        name: getUser.value.name,
        phone: getUser.value.phone,
        address: getUser.value.address,
        // Add other fields you want to update
      };
      const headers = {
        'Authorization': `Bearer ${token}`,
        'Content-Type': 'application/json',
        'Accept': 'application/json',
      };
      const response = await fetch('https://cms.bookaja.com/api/v1/profile', {
        method: 'POST', // Still POST because of _method=PUT for Laravel
        headers: headers,
        body: JSON.stringify(payload), // Send the payload as a JSON string in the body
      });
      const responseData = await response.json(); // Parse the JSON response
      if (response.ok) { // `response.ok` checks if the HTTP status is 200-299
        profileUpdateSuccess.value = true;
        setTimeout(() => profileUpdateSuccess.value = false, 3000);
        // Optionally re-fetch user data to ensure UI is up-to-date
        getUser.value = await getUserData();
      } else {
        // Handle API errors based on the responseData
        profileUpdateError.value = responseData.message || 'Gagal memperbarui profil. Silakan coba lagi.';
        console.error('API Error:', responseData);
      }
    } catch (error: any) {
      profileUpdateError.value = error.message || 'Terjadi kesalahan jaringan atau server.';
      console.error('Update Profile Error:', error);
    }
  };
</script>
<template>
  <div v-if="showPasswordChangeSuccess" class="fixed top-5 right-5 bg-green-500 text-white py-3 px-6 rounded-lg shadow-lg z-[160] transition-all duration-300 ease-out" :class="showPasswordChangeSuccess ? 'opacity-100 translate-x-0' : 'opacity-0 translate-x-full'"> Password berhasil diubah! </div>
  <section class="py-8 md:py-12 bg-gray-100 dark:bg-gray-100 min-h-screen">
    <AtomsContainer class="w-full">
      <div class="max-w-6xl mx-auto">
        <nav class="mb-8 overflow-x-auto pb-1 scrollbar-thin scrollbar-thumb-gray-300 dark:scrollbar-thumb-gray-300 scrollbar-track-transparent">
          <div class="flex border-b border-gray-200 dark:border-gray-700 space-x-1 sm:space-x-2 whitespace-nowrap">
            <button v-for="item in tabMenuItems" :key="item.id" @click="setActiveTab(item.id)" :class="[
                'flex items-center px-3 sm:px-4 py-3 text-sm font-medium leading-5 focus:outline-none transition-colors duration-150 ease-in-out',
                activeTab === item.id
                  ? 'border-blue-600 text-blue-600 border-b-2 font-semibold'
                  : 'text-gray-500 hover:text-gray-800 hover:border-gray-300 dark:text-gray-700 dark:hover:text-gray-800 dark:hover:border-gray-300 border-b-2 border-transparent'
              ]">
              <span v-if="item.icon" class="mr-2 text-base">{{ item.icon }}</span>
              <span>{{ item.label }}</span>
            </button>
          </div>
        </nav>
        <main>
          <div class="bg-white dark:bg-white rounded-lg shadow-lg p-6 md:p-8 min-h-[400px]">
            <div v-if="activeTab === 'akun' && getUser">
              <h2 class="text-2xl font-semibold text-gray-800 dark:text-gray-800 mb-6">Detail Akun</h2>
              <form @submit.prevent="handleProfileUpdate" class="space-y-4 max-w-lg">
                <div>
                  <label for="profileFullName" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Nama Lengkap</label>
                  <input type="text" id="profileFullName" v-model="getUser.name" class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500 sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-black">
                </div>
                <div>
                  <label for="profileEmail" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Email</label>
                  <input type="email" id="profileEmail" v-model="getUser.email" readonly class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm bg-gray-100 sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-gray-400 cursor-not-allowed">
                </div>
                <div>
                  <label for="profileWhatsapp" class="block text-sm font-medium text-gray-700 dark:text-gray-700">No. WhatsApp</label>
                  <input type="tel" id="profileWhatsapp" v-model="getUser.phone" class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500 sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-black">
                </div>
                <div>
                  <label for="profileAddress" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Alamat</label>
                  <input type="text" id="profileAddress" v-model="getUser.address" class="mt-1 block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm focus:outline-none focus:ring-blue-500 focus:border-blue-500 sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-black">
                </div>
                <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 mt-4">Simpan Perubahan</button>
              </form>
            </div>
            <div v-if="activeTab === 'gantiPassword'">
              <h2 class="text-2xl font-semibold text-gray-800 dark:text-gray-800 mb-6">Ganti Password</h2>
              <form @submit.prevent="handleChangePassword" class="space-y-4 max-w-lg">
                <div>
                  <label for="oldPassword" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Password Lama</label>
                  <input type="password" id="oldPassword" v-model="oldPassword" class="mt-1 block w-full px-3 py-2 border rounded-md shadow-sm focus:outline-none sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-black" :class="passwordChangeErrors.oldPassword ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-500 focus:border-blue-500'">
                  <p v-if="passwordChangeErrors.oldPassword" class="text-red-500 text-xs mt-1">{{ passwordChangeErrors.oldPassword }}</p>
                </div>
                <div>
                  <label for="newPassword" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Password Baru</label>
                  <input type="password" id="newPassword" v-model="newPassword" class="mt-1 block w-full px-3 py-2 border rounded-md shadow-sm focus:outline-none sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-black" :class="passwordChangeErrors.newPassword ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-500 focus:border-blue-500'">
                  <p v-if="passwordChangeErrors.newPassword" class="text-red-500 text-xs mt-1">{{ passwordChangeErrors.newPassword }}</p>
                </div>
                <div>
                  <label for="confirmNewPassword" class="block text-sm font-medium text-gray-700 dark:text-gray-700">Konfirmasi Password Baru</label>
                  <input type="password" id="confirmNewPassword" v-model="confirmNewPassword" class="mt-1 block w-full px-3 py-2 border rounded-md shadow-sm focus:outline-none sm:text-sm dark:bg-gray-100 dark:border-gray-600 dark:text-black" :class="passwordChangeErrors.confirmNewPassword ? 'border-red-500 focus:ring-red-300' : 'border-gray-300 focus:ring-blue-500 focus:border-blue-500'">
                  <p v-if="passwordChangeErrors.confirmNewPassword" class="text-red-500 text-xs mt-1">{{ passwordChangeErrors.confirmNewPassword }}</p>
                </div>
                <button type="submit" class="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500 mt-4">Ubah Password</button>
              </form>
            </div>
          </div>
        </main>
      </div>
    </AtomsContainer>
  </section>
</template>
<style scoped>
  /* Gaya spesifik untuk halaman Profil jika diperlukan */
  /* Styling untuk scrollbar pada menu tab horizontal (jika banyak item) */
  .scrollbar-thin {
    scrollbar-width: thin;
    scrollbar-color: theme('colors.gray.300') theme('colors.gray.100');
    /* thumb track */
  }

  .dark .scrollbar-thin {
    scrollbar-color: theme('colors.gray.600') theme('colors.gray.800');
    /* thumb track dark */
  }

  .scrollbar-thin::-webkit-scrollbar {
    height: 6px;
    /* Tinggi scrollbar horizontal */
  }

  .scrollbar-thin::-webkit-scrollbar-track {
    background-color: theme('colors.gray.100');
    border-radius: 3px;
  }

  .dark .scrollbar-thin::-webkit-scrollbar-track {
    background-color: theme('colors.gray.800');
  }

  .scrollbar-thin::-webkit-scrollbar-thumb {
    background-color: theme('colors.gray.400');
    border-radius: 3px;
  }

  .dark .scrollbar-thin::-webkit-scrollbar-thumb {
    background-color: theme('colors.gray.500');
  }

  .scrollbar-thin::-webkit-scrollbar-thumb:hover {
    background-color: theme('colors.gray.500');
  }

  .dark .scrollbar-thin::-webkit-scrollbar-thumb:hover {
    background-color: theme('colors.gray.400');
  }

  /* Animasi untuk notifikasi (opsional) */
  .fixed.top-5.right-5 {
    /* animation: slideInFromRight 0.5s ease-out forwards; */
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