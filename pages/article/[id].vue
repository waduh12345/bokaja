<template>
  <section class="h-[340px] md:h-[300px] bg-[#0E2B4E] bg-cover bg-center">
    <AtomsContainer class="h-full">
      <!-- Judul -->
      <div class="grid grid-cols-1 sm:grid-cols-1 md:grid-cols-1 gap-6 h-full">
        <div class="relative min-h-[180px] h-full flex items-center justify-center">
          <div class="absolute left-0 top-0 h-full w-full flex justify-end">
            <span class="flex opacity-20">
              <span class="w-16 h-32 rounded-l-full flex bg-primary blur-2xl"></span>
              <span class="w-16 h-32 rounded-r-full flex bg-[#f88fc2] blur-2xl mt-14"></span>
            </span>
          </div>
          <div class="relative mt-[145px]" v-if="blog">
            <h3 class="text-center text-gray-300 text-2xl md:text-3xl font-semibold">{{ blog.title }}</h3>
            <h3 class="text-center text-gray-300 text-xl md:text-2xl mt-2">Published Date: {{ blog.date }}</h3>
          </div>
          <div class="relative mt-[105px]" v-else>
            <h3 class="text-center text-gray-300 text-5xl font-semibold">Blog 🧑‍🎓</h3>
            <h3 class="text-center text-gray-300 text-2xl mt-2">Solusi Katering Sehat, Tanpa Kompromi Rasa</h3>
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
    
  </template>
  
  <script setup>
  useHead({
  // Title yang informatif dan menarik
  title: "Sewa Villa, Apartemen, Rumah & Properti Lainnya - BOOKAJA",
  htmlAttrs: {
    lang: "id",
  },
  meta: [
    {
      name: "description",
      content: "Temukan dan pesan villa, apartemen, rumah, atau properti liburan impian Anda dengan mudah. Harga terbaik untuk sewa harian, mingguan, dan bulanan di seluruh Indonesia. Pesan sekarang di BOOKAJA!",
    },
    {
      name: "keywords",
      content: "sewa properti, sewa villa, sewa apartemen, sewa rumah harian, penginapan murah, booking villa online, villa di Bali, apartemen di Jakarta, homestay, guesthouse, sewa mingguan, sewa bulanan, properti untuk liburan, akomodasi, BOOKAJA",
    },
    { name: "robots", content: "index, follow" },

    // Open Graph (untuk media sosial seperti Facebook, LinkedIn)
    { property: "og:title", content: "Sewa Villa, Apartemen & Properti Terbaik - BOOKAJA" },
    { property: "og:description", content: "Pesan properti liburan atau hunian sementara dengan mudah dan aman. Temukan ribuan pilihan villa, apartemen, dan rumah di seluruh Indonesia." },
    { property: "og:image", content: "https://bookaja.com/og-image-properti.jpg" }, // Ganti dengan URL gambar utama Anda
    { property: "og:url", content: "https://bookaja.com" }, // Ganti dengan URL website Anda
    { property: "og:type", content: "website" },
    { property: "og:site_name", content: "BOOKAJA" },


    // Twitter Card (untuk pratinjau di Twitter)
    { name: "twitter:card", content: "summary_large_image" },
    { name: "twitter:title", content: "Sewa Villa, Apartemen & Properti Terbaik - BOOKAJA" },
    { name: "twitter:description", content: "Pesan properti liburan atau hunian sementara dengan mudah dan aman. Temukan ribuan pilihan villa, apartemen, dan rumah di seluruh Indonesia." },
    { name: "twitter:image", content: "https://bookaja.com/twitter-image-properti.jpg" }, // Ganti dengan URL gambar untuk Twitter
  ],
  link: [
    { rel: "icon", type: "image/x-icon", href: "/favicon.ico" }, // Ganti dengan path favicon Anda
    { rel: "canonical", href: "https://bookaja.com" }, // Ganti dengan URL kanonikal halaman ini
  ],
});


  import { useRoute, useRouter } from 'vue-router';
  import { ref, onMounted } from 'vue';
  
  const route = useRoute();
  const router = useRouter();
  const blog = ref(null); // Data blog yang diambil dari API
  
  // Fungsi untuk fetch data blog dari API berdasarkan ID
  const fetchBlog = async (category, id) => {
    try {
      const response = await fetch(`https://cms.bookaja.com/api/v1/web/articles/${category}/${id}`);
      if (!response.ok) {
        throw new Error(`HTTP error! status: ${response.status}`);
      }
      const data = await response.json();
      console.log('Data blog:', data.data);
  
      // Pastikan sesuai dengan response API kamu
      if (data && data.data) {
        blog.value = {
          id: data.data.id,
          category: data.data.article_category,
          title: data.data.title,
          image: data.data?.media?.[0]?.original_url || '/images/slider-bugarrasa.png', 
          date: data.data.created_at ? new Date(data.data.created_at).toLocaleDateString('id-ID', { day: 'numeric', month: 'long', year: 'numeric' }) : '-',
          content: data.data.content,
        };
      } else {
        blog.value = null;
      }
    } catch (error) {
      console.error('Gagal memuat data blog:', error);
      blog.value = null;
    }
  };
  
  // Ambil ID dari route dan fetch data saat component mount
  onMounted(() => {
    const blogId = route.params.id; // Ambil ID dari route param
    const category = route.query.category; // Ambil ID dari route param
    fetchBlog(category, blogId); // Panggil fetch blog berdasarkan ID
  });
  
  // Fungsi kembali ke halaman blog list
  const goBack = () => {
    router.push('/news');
  };
  </script>
  