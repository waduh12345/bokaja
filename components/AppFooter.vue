<template>
  <footer
    class="bg-[#ECF3FE] dark:bg-[#ECF3FE]"
  >
    <div
      class="max-w-7xl mx-auto px-6 py-12 grid grid-cols-1 md:grid-cols-[2fr_1.5fr_1.5fr] gap-10"
    >
      <div>
        <NuxtLink to="/" class="flex items-center gap-3">
          <NuxtImg
            :src="logo"
            alt="PT. Globalindo Jakarta" class="h-12 w-auto" />
        </NuxtLink>
        <p class="text-black dark:text-text-black mt-4 text-justify">
          Agen perekrutan dan penempatan awak kapal indonesia ke luar negeri. Kami menyediakan pelaut berkualitas tinggi yang berpengalaman dan terlatih secara profesional. Kami melakukan penempatan kerja untuk pelaut Indonesia di kapal luar negeri.
        </p>
      </div>

      <div>
        <h3 class="text-lg font-semibold text-black dark:text-black mb-4"> Navigasi
        </h3>
        <ul class="grid grid-cols-1 md:grid-cols-2 gap-1">
          <li v-for="link in quickLinks" :key="link.href">
            <NuxtLink
              :to="link.href"
              class="text-black dark:text-black hover:text-primary transition" >
              {{ link.text }}
            </NuxtLink>
          </li>
        </ul>
      </div>

      <div>
        <h3 class="text-lg font-semibold text-black dark:text-black mb-4"> Kontak
        </h3>
        <div class="grid grid-cols-5 gap-x-5 gap-y-5"> 
          <a href="mailto:ptglobalindojkt.river@gmail.com" class="flex text-left text-black dark:text-black"> 
            <NuxtImg src="/images/icon/email-black.png" alt="ptglobalindojkt.river@gmail.com" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="https://wa.me/6281339537328" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/whatsapp-black.png" alt="WhatsApp JASAKODING.AI" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="#" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/facebook-black.png" alt="Facebook JASAKODING.AI" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="#" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/instagram-black.png" alt="Instagram JASAKODING.AI" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="#" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/tiktok-black.png" alt="TikTok JASAKODING.AI" class="w-full h-full md:w-full md:h-full" />
          </a>
        </div>
        <p class="pt-4 text-black dark:text-black text-justify">Propam Tower @Ciputra International, RT.14/RW.04, Kec.Cengkareng, Kota Jakarta Barat, Daerah Khusus Ibukota Jakarta 11740</p>
      </div>
    </div>

    <div
      class="py-4 bg-text-black dark:bg-[#0152C8] bg-[#0152C8] text-center text-gray-200 dark:text-gray-200" >
      &copy; {{ new Date().getFullYear() }} PT Globalindo Jakarta. All Right Reserved
    </div>
  </footer>
</template>

<script lang="ts" setup>
  const quickLinks = [
    { text: "Home", href: "/" },
    { text: "Profil", href: "/profil/sejarah" },
    { text: "Apply", href: "/lowongan-kerja" },
    { text: "Galeri", href: "/galeri" },
    { text: "Blog", href: "/blog" },
    { text: "Hubungi Kami", href: "/hubungi-kami" },
  ];

  const logo = ref('/logo-globalindo.png');
  // const app_name = ref(); // Jika tidak digunakan, bisa dihapus atau dikomentari
</script>