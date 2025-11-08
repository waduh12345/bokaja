<script setup lang="ts">
import { reactive, toRefs, ref, nextTick, onMounted } from 'vue'; // Import yang dibutuhkan
import { getSetting } from "@/composables/utils";

const home = ref<any>(null);
onMounted(async () => {
  home.value = await getSetting();
});

interface FormData {
  name: string;
  phone: string; // Ini nomor telepon pengirim
  email: string;
  message: string;
}

const form = reactive<FormData>({
  name: "",
  phone: "",
  email: "",
  message: "",
});

const formRefs = toRefs(form); // Tetap bisa digunakan jika ada watcher atau keperluan lain
const errors = ref<Partial<FormData>>({});
const isLoading = ref(false); // Bisa kita gunakan untuk feedback singkat

const validateForm = async (): Promise<boolean> => {
  errors.value = {};

  (Object.keys(form) as Array<keyof FormData>).forEach((key) => {
    if (!form[key]) {
      errors.value[key] = "Kolom ini wajib diisi";
    }
  });

  // Validasi email (opsional, bisa lebih kompleks)
  const emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (form.email && !emailPattern.test(form.email)) {
    errors.value.email = "Format email tidak valid.";
  }

  // Validasi nomor telepon (WhatsApp)
  // Pola ini mengizinkan nomor dimulai dengan 08 atau +62 atau 62, diikuti 8-13 digit angka
  const whatsappPattern = /^(08\d{8,13}|(\+62|62)\d{8,13})$/;
  if (form.phone && !whatsappPattern.test(form.phone.replace(/\s|-/g, ''))) { // Hapus spasi atau strip sebelum validasi
    errors.value.phone =
      "Nomor Telepon harus valid (Contoh: 08123456789 atau +628123456789)";
  }

  await nextTick();
  return Object.keys(errors.value).length === 0;
};

const submitForm = async () => {
  if (await validateForm()) {
    isLoading.value = true; // Aktifkan loading untuk feedback

    // Nomor WhatsApp tujuan (Admin/Penerima Pesan Kontak)
    const NAMA_PENERIMA_WA = "Admin PRODUCT DIGITAL"; // Ganti sesuai kebutuhan
    const NOMOR_WA_TUJUAN = home.value.phone; // GANTI DENGAN NOMOR WA TUJUAN YANG BENAR

    let waMessage = `Halo ${NAMA_PENERIMA_WA},\n\nSaya ingin menghubungi Anda melalui form kontak website.\nBerikut adalah detail saya:\n\n`;
    waMessage += `Nama: ${form.name}\n`;
    waMessage += `Nomor Telepon: ${form.phone}\n`;
    waMessage += `Email: ${form.email}\n`;
    waMessage += `Pesan:\n${form.message}\n\n`;
    waMessage += `Mohon tanggapannya.\nTerima kasih.`;

    const encodedMessage = encodeURIComponent(waMessage);
    const whatsappURL = `https://wa.me/${NOMOR_WA_TUJUAN}?text=${encodedMessage}`;

    // Buka link WhatsApp di tab baru
    window.open(whatsappURL, '_blank');

    // Beri tahu pengguna dan reset form
    // Diberi sedikit delay agar pengguna sempat melihat spinner jika ada
    setTimeout(() => {
        alert("Anda akan diarahkan ke WhatsApp untuk mengirim pesan. Silakan periksa kembali pesan Anda dan tekan KIRIM.");

        // Reset form
        Object.keys(form).forEach((key) => (form[key as keyof FormData] = ""));
        errors.value = {}; // Bersihkan juga error messages
        isLoading.value = false; // Nonaktifkan loading
    }, 500); // Delay 0.5 detik

  } else {
    // Jika validasi gagal, pastikan loading tidak aktif
    isLoading.value = false;
    alert("Harap periksa kembali isian formulir Anda. Ada kolom yang belum terisi atau tidak valid.");
  }
};
</script>

<template>
  <section class="py-8" id="register">
    <AtomsContainer>
      <div class="w-full relative py-8 md:py-10 px-6 md:px-8 rounded-2xl">
        <div class="mx-auto max-w-5xl grid grid-cols-1 md:grid-cols-2 gap-10 items-center">
          <!-- Kolom Kiri: Form Input -->
          <div>
            <h2 class="text-black-800 dark:text-black font-bold text-3xl md:text-4xl mb-8 mt-[-40px]">
              Hubungi
              <span
                class="text-transparent bg-clip-text bg-gradient-to-br from-primary to-[#8cd66a]"
                style="color: #0151CA!important;"
              >
                Kami
              </span>
            </h2>
            <div class="space-y-5">
              <div>
                  <p class="text-left pb-2 text-black font-semibold">Nama</p>
                  <input
                    v-model="formRefs.name.value"
                    type="text"
                    placeholder="Masukkan nama"
                    class="w-full p-3 border rounded-md focus:ring-2 focus:ring-blue-500"
                  />
                  <p v-if="errors.name" class="text-red-500 text-sm mt-1">
                    {{ errors.name }}
                  </p>
                </div>
              <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div>
                  <p class="text-left pb-2 text-black font-semibold">Email</p>
                  <input
                    v-model="formRefs.email.value"
                    type="email"
                    placeholder="Contoh: sample@gmail.com"
                    class="w-full p-3 border rounded-md focus:ring-2 focus:ring-blue-500"
                  />
                  <p v-if="errors.email" class="text-red-500 text-sm mt-1">
                    {{ errors.email }}
                  </p>
                </div>
                <div>
                  <p class="text-left pb-2 text-black font-semibold">Nomor Telepon</p>
                  <input
                    v-model="formRefs.phone.value"
                    type="text"
                    placeholder="Contoh: 08123456789"
                    class="w-full p-3 border rounded-md focus:ring-2 focus:ring-blue-500"
                  />
                  <p v-if="errors.phone" class="text-red-500 text-sm mt-1">
                    {{ errors.phone }}
                  </p>
                </div>
              </div>

              <div>
                <p class="text-left pb-2 text-black font-semibold">Pesan</p>
                <textarea
                  v-model="formRefs.message.value"
                  class="w-full p-3 border rounded-md focus:ring-2 focus:ring-blue-500 h-24"
                ></textarea>
                <p v-if="errors.message" class="text-red-500 text-sm mt-1">
                  {{ errors.message }}
                </p>
              </div>
              <button
                @click="submitForm"
                :disabled="isLoading"
                class="w-full bg-green-600 hover:bg-green-700 text-white py-3 rounded-md font-semibold text-lg transition duration-300 flex justify-center items-center"
                style="background-color: #0151CA!important;"
              >
                <span
                  v-if="isLoading"
                  class="animate-spin h-5 w-5 border-4 border-white border-t-transparent rounded-full mr-2"
                ></span>
                Submit
              </button>
            </div>
          </div>

          <!-- Kolom Kanan: Informasi Kontak -->
          <div class="flex flex-col items-start justify-center p  x-2">
            <h3 class="text-black font-semibold text-2xl mb-6">Informasi Lebih Lanjut</h3>
            <p class="text-black text-xl">Untuk informasi lebih lanjut, silakan hubungi kami melalui kontak di bawah ini atau datang langsung ke kantor pada jam operasional.</p>
            <div class="mt-4">
              <p class="text-left pb-2 text-black font-semibold">Alamat Kantor Kami</p>
              <p class="text-black">{{ home.address }}</p>
            </div>
            <div class="mt-4">
              <p class="text-left pb-2 text-black font-semibold">Nomor Telepon</p>
              <p class="text-black">{{ home.phone }}</p>
            </div>
            <div class="mt-4">
              <p class="text-left pb-2 text-black font-semibold">E-Mail</p>
              <p class="text-black">{{ home.email }}</p>
            </div>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>
