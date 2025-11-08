<template>
  <footer
    class="bg-[#efefef] dark:bg-[#efefef]"
  >
    <div
      class="max-w-7xl mx-auto px-6 py-12 grid grid-cols-1 md:grid-cols-4 gap-10"
    >
      <div>
        <h3 class="text-lg font-semibold text-black dark:text-black mb-4"> Company
        </h3>
        <ul class="grid grid-cols-1 md:grid-cols-1 gap-1">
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
        <h3 class="text-lg font-semibold text-black dark:text-black mb-4"> Support
        </h3>
        <ul class="grid grid-cols-1 md:grid-cols-1 gap-1">
          <li v-for="link in supportLinks" :key="link.href">
            <NuxtLink
              :to="link.href"
              class="text-black dark:text-black hover:text-primary transition" >
              {{ link.text }}
            </NuxtLink>
          </li>
        </ul>
      </div>

      <div>
        <h3 class="text-lg font-semibold text-black dark:text-black mb-4"> Rules
        </h3>
        <ul class="grid grid-cols-1 md:grid-cols-1 gap-1">
          <li v-for="link in rulesLinks" :key="link.href">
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
          <a href="mailto:cs@bookaja.com" class="flex text-left text-black dark:text-black"> 
            <NuxtImg src="/images/icon/email-black.png" alt="cs@bookaja.com" class="w-full h-full md:w-full md:h-full" />
          </a>
        <a href="https://wa.me/6281227207692" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/whatsapp-black.png" alt="WhatsApp BOOKAJA" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="https://www.facebook.com/share/1NLnLEEEkN/" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/facebook-black.png" alt="Facebook BOOKAJA" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="https://www.instagram.com/officialbookaja" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/instagram-black.png" alt="Instagram BOOKAJA" class="w-full h-full md:w-full md:h-full" />
          </a>
          <a href="https://www.tiktok.com/@adm1.bookaja?_t=ZS-8xgnAdHQens&_r=1" target="_blank" rel="noopener noreferrer" class="flex text-left text-black dark:text-black">
            <NuxtImg src="/images/icon/tiktok-black.png" alt="TikTok BOOKAJA" class="w-full h-full md:w-full md:h-full" />
          </a>
        </div>
      </div>
    </div>

    <div
      class="py-4 bg-[#0E2B4E] text-center text-gray-200 dark:text-gray-200" >
      &copy; {{ new Date().getFullYear() }} BOOKAJA
    </div>
  </footer>
</template>

<script lang="ts" setup>
  const quickLinks = [
    { text: "About Us", href: "/about-us" },
    { text: "Articles & News", href: "/article" },
    { text: "Property Management", href: "/property-management" },
  ];

  const supportLinks = [
    { text: "FAQ", href: "/faq" },
    { text: "Contact", href: "/contact" },
    { text: "Login (Properti)", href: "https://cms.bookaja.com/login" },
  ];

  const rulesLinks = [
    { text: "Terms of service", href: "/term-of-service" },
    { text: "Privacy Policy", href: "/privacy-policy" },
  ];

  const logo = ref('/logo-karuhun-developer.png');
  // const app_name = ref(); // Jika tidak digunakan, bisa dihapus atau dikomentari
</script>