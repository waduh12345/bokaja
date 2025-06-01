<template>
  <section class="h-[340px] md:h-[300px] bg-[#0151CA] bg-cover bg-center">
    <AtomsContainer class="h-full">
      <!-- Judul -->
      <div class="grid grid-cols-1 sm:grid-cols-1 md:grid-cols-1 gap-6 h-full">
        <div
          class="relative min-h-[180px] h-full flex items-center justify-center"
        >
          <div class="absolute left-0 top-0 h-full w-full flex justify-end">
            <span class="flex opacity-20">
              <span
                class="w-16 h-32 rounded-l-full flex bg-primary blur-2xl"
              ></span>
              <span
                class="w-16 h-32 rounded-r-full flex bg-[#f88fc2] blur-2xl mt-14"
              ></span>
            </span>
          </div>
          <div class="relative mt-[145px]" v-if="blog">
            <h3
              class="text-center text-gray-300 text-2xl md:text-3xl font-semibold"
            >
              {{ blog.title }}
            </h3>
            <h3 class="text-center text-gray-300 text-xl md:text-2xl mt-2">
              Published Date: {{ blog.date }}
            </h3>
          </div>
          <div class="relative mt-[105px]" v-else>
            <h3 class="text-center text-gray-300 text-5xl font-semibold">
              Blog 🧑‍🎓
            </h3>
            <h3 class="text-center text-gray-300 text-2xl mt-2">
              Dari Impian ke Pelayaran, Wujudkan Karirmu di Lautan Bersama Kami
            </h3>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
  <section class="pt-8 md:pt-8 py-12">
    <AtomsContainer>
      <div class="lg:h-full w-full">
        <div class="relative">
          <div v-if="blog">
            <img
              :src="blog.image"
              :alt="blog.title"
              class="w-full h-96 object-cover rounded-xl my-6"
            />
            <div
              class="blog-content text-black-600 dark:text-black-300 text-md leading-relaxed pt-4"
              v-html="blog.content"
            ></div>
          </div>
          <div v-else class="text-center text-black-600 dark:text-black-300">
            <p>Blog tidak ditemukan.</p>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
  <!-- Ikon WhatsApp Mengambang -->
  <a
    href="https://wa.me/6281339537328"
    target="_blank"
    class="fixed bottom-8 right-6 bg-[#0152C8] hover:bg-[#ECF3FE] text-white p-4 rounded-full shadow-lg flex items-center justify-center transition-transform transform hover:scale-110"
  >
    <img src="/images/icon-whatsapp.svg" alt="WhatsApp" class="w-6 h-6" />
  </a>
</template>

<script setup>
useHead({
  title: "PT Globalindo Jakarta International Crew Recruitment",
  htmlAttrs: {
    lang: "id",
  },
  meta: [
    {
      name: "description",
      content:
        "Jika Anda mencari agensi untuk bisa bekerja di kapal Pesiar,kapal Tangker,kapal Ikan, kapal tongkang untuk membantu Anda mencapai cita cita dan keinginan, Anda telah datang ke tempat yang tepat. Kami dapat membantu Anda untuk bekerja ke negara tujuan dengan proses cepat dan biaya yang minimalis.",
    },
    {
      name: "keywords",
      // PERBAIKAN KEYWORDS DI SINI:
      content:
        "PT Globalindo Jakarta International, agen pelaut, lowongan kerja kapal, kerja di kapal, awak kapal, pelaut Indonesia, crewing agency Indonesia, manning agency Jakarta, lowongan kapal pesiar, kerja kapal tanker, lowongan kapal ikan, kerja kapal kargo, kerja kapal tongkang, penyalur pelaut resmi, rekrutmen awak kapal, agen resmi pelaut, lowongan pelaut terbaru, kerja pelaut luar negeri",
    },
    { name: "robots", content: "index, follow" },

    // Open Graph
    {
      property: "og:title",
      content: "PT Globalindo Jakarta International Crew Recruitment",
    },
    {
      property: "og:description",
      content:
        "Jika Anda mencari agensi untuk bisa bekerja di kapal Pesiar,kapal Tangker,kapal Ikan, kapal tongkang untuk membantu Anda mencapai cita cita dan keinginan, Anda telah datang ke tempat yang tepat. Kami dapat membantu Anda untuk bekerja ke negara tujuan dengan proses cepat dan biaya yang minimalis.",
    },
    { property: "og:image", content: "/og-image.png" }, // Pastikan gambar ini ada di folder public Anda
    { property: "og:url", content: "https://globalindojakarta.com" },
    { property: "og:type", content: "website" },

    // Twitter Card
    { name: "twitter:card", content: "summary_large_image" },
    {
      name: "twitter:title",
      content: "PT Globalindo Jakarta International Crew Recruitment",
    },
    {
      name: "twitter:description",
      content:
        "Jika Anda mencari agensi untuk bisa bekerja di kapal Pesiar,kapal Tangker,kapal Ikan, kapal tongkang untuk membantu Anda mencapai cita cita dan keinginan, Anda telah datang ke tempat yang tepat. Kami dapat membantu Anda untuk bekerja ke negara tujuan dengan proses cepat dan biaya yang minimalis.",
    },
    { name: "twitter:image", content: "/og-image.png" }, // Pastikan gambar ini ada di folder public Anda
  ],
  link: [
    { rel: "icon", type: "image/png", href: "/logo-logo-globalindo.png" }, // Pastikan logo ini ada di folder public
    { rel: "canonical", href: "https://globalindojakarta.com" },
  ],
});

import { useRoute, useRouter } from "vue-router";
import { ref, onMounted } from "vue";

const route = useRoute();
const router = useRouter();
const blog = ref(null); // Data blog yang diambil dari API

// Fungsi untuk fetch data blog dari API berdasarkan ID
const fetchBlog = async (id) => {
  try {
    const response = await fetch(
      `https://cms.globalindojakarta.com/api/blog/${id}`
    );
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    const data = await response.json();
    console.log("Data blog:", data.data);

    // Pastikan sesuai dengan response API kamu
    if (data && data.data) {
      blog.value = {
        id: data.data.id,
        title: data.data.title,
        image: data.data.media[0].original_url, // Sesuaikan path image
        date: data.data.created_at
          ? new Date(data.data.created_at).toLocaleDateString("id-ID", {
              day: "numeric",
              month: "long",
              year: "numeric",
            })
          : "-",
        content: data.data.content,
      };
    } else {
      blog.value = null;
    }
  } catch (error) {
    console.error("Gagal memuat data blog:", error);
    blog.value = null;
  }
};

// Ambil ID dari route dan fetch data saat component mount
onMounted(() => {
  const blogId = route.params.id; // Ambil ID dari route param
  fetchBlog(blogId); // Panggil fetch blog berdasarkan ID
});

// Fungsi kembali ke halaman blog list
const goBack = () => {
  router.push("/news");
};
</script>
