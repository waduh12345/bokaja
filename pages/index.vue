<script setup lang="ts">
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
</script>
<template>
  <div>
    <SectionsHomeHeroSection />
    <SectionsHomeAbout />
    <SectionsHomeProdukUnggulan />
    <SectionsHomeProgram />
    <!-- <SectionsHomeBersama /> -->
    <SectionsHomeKenapa />
    <!-- <SectionsHomeAyo /> -->
    <!-- <SectionsHomePartnership /> -->
    <SectionsHomeTestimoni />
    <SectionsHomeCta />

    <!-- Ikon WhatsApp Mengambang -->
    <a
      href="https://wa.me/6281339537328"
      target="_blank"
      class="fixed bottom-8 right-6 bg-[#0152C8] hover:bg-[#ECF3FE] text-white p-4 rounded-full shadow-lg flex items-center justify-center transition-transform transform hover:scale-110"
    >
      <img src="/images/icon-whatsapp.svg" alt="WhatsApp" class="w-6 h-6" />
    </a>
  </div>
</template>
