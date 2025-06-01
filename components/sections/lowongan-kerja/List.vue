<script setup lang="ts">
import { useRoute, useRouter } from 'vue-router'; // useRouter tidak digunakan, bisa dihapus jika tidak ada keperluan lain
import { ref, onMounted } from 'vue'; // onMounted tidak digunakan, bisa dihapus jika tidak ada keperluan lain

const form = ref({
  name: "",
  email: "",
  whatsapp: "", // Ini nomor WhatsApp pelamar
  gender: "",
  birth_date: "",
});

const pdfFile = ref<File | null>(null);
const fileInputRef = ref<HTMLInputElement | null>(null); // Ref untuk input file

const handleFileChange = (event: Event) => {
  const target = event.target as HTMLInputElement;
  if (target.files && target.files.length > 0) {
    pdfFile.value = target.files[0];
  } else {
    pdfFile.value = null;
  }
};

const handleSubmit = () => {
  // Validasi dasar (opsional, karena input sudah 'required')
  if (!form.value.name || !form.value.email || !form.value.whatsapp || !form.value.gender || !form.value.birth_date) {
    alert("Harap lengkapi semua kolom formulir.");
    return;
  }

  // Nomor WhatsApp tujuan (Admin/Perekrut)
  const NAMA_PENERIMA_WA = "Admin Rekrutmen"; // Ganti dengan nama yang sesuai jika perlu di pesan
  const NOMOR_WA_TUJUAN = "6281339537328"; // Ganti dengan nomor WhatsApp tujuan yang benar

  let message = `Halo ${NAMA_PENERIMA_WA},\n\nSaya ingin mendaftar untuk karir di PT Globalindo Jakarta.\nBerikut adalah data diri saya:\n\n`;
  message += `Nama Lengkap: ${form.value.name}\n`;
  message += `Email: ${form.value.email}\n`;
  message += `No. WhatsApp: ${form.value.whatsapp}\n`;
  message += `Jenis Kelamin: ${form.value.gender}\n`;
  message += `Tanggal Lahir: ${form.value.birth_date}\n`;

  if (pdfFile.value) {
    message += `\nSaya juga telah menyiapkan file CV/dokumen (${pdfFile.value.name}) yang akan saya kirimkan secara manual melalui chat ini.\n`;
  }

  message += "\nMohon informasi dan arahan selanjutnya.\nTerima kasih.";

  const encodedMessage = encodeURIComponent(message);
  const whatsappURL = `https://wa.me/${NOMOR_WA_TUJUAN}?text=${encodedMessage}`;

  // Buka link WhatsApp di tab baru
  window.open(whatsappURL, '_blank');

  // Beri tahu pengguna dan reset form
  alert("Anda akan diarahkan ke WhatsApp. Silakan periksa kembali pesan Anda dan tekan KIRIM. Jika Anda melampirkan file, mohon kirimkan secara manual di chat WhatsApp.");

  // Reset form
  form.value = {
    name: "",
    email: "",
    whatsapp: "",
    gender: "",
    birth_date: "",
  };
  pdfFile.value = null;
  if (fileInputRef.value) {
    fileInputRef.value.value = ""; // Reset tampilan input file
  }
};

// onMounted bisa dihapus jika tidak ada logika inisialisasi
// onMounted(() => {
// });
</script>
<template>
  <section class="py-8 md:py-20" id="profile">
    <AtomsContainer>
      <div class="lg:w-5/5 w-full bg-white rounded-xl shadow-md p-8 mt-[-60px]">
        <h2 class="text-2xl font-bold mb-6 text-center text-black">
          Form Pendaftaran
        </h2>
        <form class="grid grid-cols-1 gap-4" @submit.prevent="handleSubmit">
          <input type="text" v-model="form.name" placeholder="Nama Lengkap" required class="border p-2 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none" />
          <input type="email" v-model="form.email" placeholder="Email" required class="border p-2 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none" />
          <input type="tel" v-model="form.whatsapp" placeholder="No. WhatsApp Aktif Anda" required class="border p-2 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none" />
          <select v-model="form.gender" required class="border p-2 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none">
            <option value="" disabled>Pilih Jenis Kelamin</option>
            <option value="Laki-laki">Laki-laki</option>
            <option value="Perempuan">Perempuan</option>
          </select>
          <input type="date" v-model="form.birth_date" placeholder="Tanggal Lahir" required class="border p-2 rounded focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none" />
          <label for="file-upload" class="block text-sm font-medium text-gray-700">Upload CV/Dokumen (PDF)</label>
          <input
            id="file-upload"
            type="file"
            accept=".pdf,application/pdf"  
            @change="handleFileChange"
            ref="fileInputRef" 
            class="border p-2 rounded file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-sm file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100 focus:ring-2 focus:ring-blue-500 focus:border-transparent outline-none"
          />
          <div v-if="pdfFile" class="text-sm text-gray-600">
            File terpilih: {{ pdfFile.name }}
          </div>

          <button type="submit" class="bg-[#0151CA] text-white py-3 rounded hover:bg-opacity-85 transition-colors duration-300 font-semibold text-lg">
            Kirim Pendaftaran via WhatsApp
          </button>
        </form>
      </div>
    </AtomsContainer>
  </section>
</template>

<style>
    @keyframes fade-in {
        from {
            opacity: 0;
            transform: translateY(20px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .animate-fade-in {
        animation: fade-in 1s ease-out forwards;
    }
    /* Tambahan styling untuk input file agar lebih menarik (opsional) */
    input[type="file"]::file-selector-button {
        margin-right: 1rem;
        padding: 0.5rem 1rem;
        border-radius: 9999px; /* rounded-full */
        border-width: 0px;
        font-size: 0.875rem; /* text-sm */
        font-weight: 600; /* font-semibold */
        --tw-bg-opacity: 1;
        background-color: rgb(239 246 255 / var(--tw-bg-opacity)); /* bg-blue-50 */
        --tw-text-opacity: 1;
        color: rgb(29 78 216 / var(--tw-text-opacity)); /* text-blue-700 */
    }
    input[type="file"]::file-selector-button:hover {
        --tw-bg-opacity: 1;
        background-color: rgb(219 234 254 / var(--tw-bg-opacity)); /* hover:bg-blue-100 */
    }
</style>