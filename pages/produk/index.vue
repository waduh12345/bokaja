<script setup lang="ts">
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

</script>
<template>
  <div>
    <SectionsProdukHero />
    <SectionsProdukList />
    <a
      href="https://wa.me/628123456789"
      target="_blank"
      class="fixed bottom-8 right-6 bg-[#0152C8] hover:bg-[#ECF3FE] text-white p-4 rounded-full shadow-lg flex items-center justify-center transition-transform transform hover:scale-110"
    >
      <img src="/images/icon-whatsapp.svg" alt="WhatsApp" class="w-6 h-6" />
    </a>
  </div>
</template>
