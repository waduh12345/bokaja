<script lang="ts" setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';
import { useCookie, useState } from '#app';
import { useRouter } from 'vue-router'; // Explicitly import useRouter

// --- Language Management ---
const langCookie = useCookie<"id" | "en">("currentLanguage", {
  default: () => "id",
});
const currentLanguage = useState<"id" | "en">(
  "currentLanguage",
  () => langCookie.value
);
const isLanguageDropdownOpen = ref(false);
const languageOptions = [
  { code: "id", text: "Bahasa Indonesia" },
  { code: "en", text: "English" },
];

const selectLanguage = (langCode: "id" | "en") => {
  currentLanguage.value = langCode;
  langCookie.value = langCode; // Update cookie
  isLanguageDropdownOpen.value = false;
};

// --- Navigation Data ---
const socialLinks = [
  { name: "Facebook", href: "https://www.facebook.com/share/1NLnLEEEkN/", icon: "facebook" }, // Replace with actual icons
  { name: "Instagram", href: "https://www.instagram.com/officialbookaja", icon: "instagram" },
  { name: "TikTok", href: "https://www.tiktok.com/@adm1.bookaja", icon: "tiktok" },
];

const topRightNavLinks = [
  { text: "Notifikasi", href: "/notifikasi", icon: "notification" },
  { text: "FAQ", href: "/faq", icon: "question" },
];

const defaultAuthLinks = {
  login: { text: "Log in", href: "/sign-in" },
  register: { text: "Register", href: "/daftar" },
  registerProperty: { text: "Register Your Property", href: "/register-your-property" },
};

const authLinks = ref({ ...defaultAuthLinks });
const statusLogin = ref(false);

const router = useRouter(); // Initialize useRouter here

onMounted(() => {
  const existingToken = localStorage.getItem('authToken');
  if (existingToken) {
    statusLogin.value = true;
    authLinks.value = {
      profile: { text: "Profile", href: "/profil" },
      logout: { text: "Logout", href: "#" },
      registerProperty: { text: "Register Your Property", href: "/register-your-property" },
    };
  }
});

// New Main Navigation Links
const mainNavLinks = [
  { text: "Home", href: "/" },
  { text: "Hotel", href: "/search?type=hotel" },
  { text: "Homestay", href: "/search?type=homestay" },
  { text: "Villa", href: "/search?type=villa" },
  { text: "Apartemen", href: "/search?type=apartmen" },
  { text: "Kost", href: "/search?type=kost" },
  { text: "Kuliner", href: "/kuliner" },
];

const handleLogout = () => {
  // 1. Hapus token dari localStorage
  localStorage.removeItem('authToken');

  // 2. Perbarui state authLinks ke kondisi default (logged-out)
  authLinks.value = { ...defaultAuthLinks };

  // 3. Alihkan pengguna ke halaman sign-in
  router.push('/sign-in');
};

// --- Mobile Menu State and Functions ---
const isMobileMenuOpen = ref(false);

const toggleMobileMenu = () => {
  isMobileMenuOpen.value = !isMobileMenuOpen.value;
  // Prevent scrolling on body when menu is open
  if (isMobileMenuOpen.value) {
    document.body.style.overflow = 'hidden';
  } else {
    document.body.style.overflow = '';
  }
};

// Close mobile menu when navigating
router.afterEach(() => {
  if (isMobileMenuOpen.value) {
    isMobileMenuOpen.value = false;
    document.body.style.overflow = '';
  }
});

// Close mobile menu on escape key
const handleEscapeKey = (event: KeyboardEvent) => {
  if (event.key === 'Escape' && isMobileMenuOpen.value) {
    toggleMobileMenu();
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleEscapeKey);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleEscapeKey);
});

</script>

<template>
  <header class="fixed inset-x-0 top-0 z-50 bg-white shadow-md">
    <div class="bg-[#0E2B4E] text-white text-xs">
      <div class="container mx-auto px-4 md:px-12 h-8 flex items-center justify-between">
        <div class="flex items-center gap-3">
          <span>Ikuti kami di</span>
          <NuxtLink
            v-for="social in socialLinks"
            :key="social.name"
            :to="social.href"
            target="_blank"
            class="hover:opacity-80"
            :aria-label="social.name"
          >
            <img class="w-5 h-5" :src="`/images/icon/${social.icon.toLowerCase()}.png`" :alt="social.name" />
          </NuxtLink>
        </div>

        <div class="flex items-center gap-4">
          <NuxtLink v-for="link in topRightNavLinks" :key="link.text" :to="link.href" class="flex items-center gap-1 hover:opacity-80">
            <span><img class="w-5 h-5" :src="`/images/icon/${link.icon}.png`" :alt="link.text" /></span>
            <span class="hidden sm:inline">{{ link.text }}</span>
          </NuxtLink>

          <div class="relative">
            <button @click="isLanguageDropdownOpen = !isLanguageDropdownOpen" class="flex items-center gap-1 hover:opacity-80">
              <span><img class="w-5 h-5" src="/images/icon/internet.png" alt="Language" /></span>
              <span class="hidden sm:inline">{{ languageOptions.find(l => l.code === currentLanguage)?.text.split(' ')[0] }}</span> <span class="text-xs transform transition-transform" :class="{'rotate-180': isLanguageDropdownOpen}">▼</span>
            </button>
            <div
              v-if="isLanguageDropdownOpen"
              class="absolute right-0 mt-2 w-40 bg-white text-black rounded-md shadow-lg py-1 z-20 border border-gray-200"
              @mouseleave="isLanguageDropdownOpen = false"
            >
              <a
                v-for="lang in languageOptions"
                :key="lang.code"
                href="#"
                @click.prevent="selectLanguage(lang.code)"
                class="block px-3 py-1.5 text-xs hover:bg-gray-100"
                :class="{ 'font-semibold bg-gray-50': currentLanguage === lang.code }"
              >
                {{ lang.text }}
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="container mx-auto px-4 md:px-12 py-3">
      <div class="flex items-center justify-between gap-4">
        <NuxtLink to="/" class="flex-shrink-0 items-center gap-2 hidden md:flex">
          <img
            src="/bookaza.png"
            alt="Toko Online Logo"
            class="h-10 md:h-12"
          />
          <span class="text-2xl font-semibold text-gray-800">BOOKAJA</span>
        </NuxtLink>
        <NuxtLink to="/" class="flex-shrink-0 items-center gap-2 md:hidden flex">
          <img
            src="/bookaza.png"
            alt="Toko Online Logo"
            class="h-10"
          />
        </NuxtLink>


        <nav class="hidden md:flex items-center justify-center flex-grow gap-x-5 lg:gap-x-7 text-sm text-[#0e2b4e]">
          <NuxtLink
            v-for="navLink in mainNavLinks"
            :key="navLink.text"
            :to="navLink.href"
            class="hover:text-[#0E2B4E] font-medium text-lg"
          >
            {{ navLink.text }}
          </NuxtLink>
        </nav>

        <div class="hidden md:flex items-center gap-x-3 lg:gap-x-4 flex-shrink-0 text-lg" v-if="authLinks.login">
          <NuxtLink :to="authLinks.login.href" class="hover:text-[#0E2B4E] font-medium">{{ authLinks.login.text }}</NuxtLink>
          <span class="text-gray-300">|</span>
          <NuxtLink :to="authLinks.register.href" class="hover:text-[#0E2B4E] font-medium">{{ authLinks.register.text }}</NuxtLink>
          <NuxtLink :to="authLinks.registerProperty.href" class="bg-[#0E2B4E] text-white px-3 py-1.5 rounded-md hover:bg-orange-600 font-medium text-md">
            {{ authLinks.registerProperty.text }}
          </NuxtLink>
        </div>

        <div class="hidden md:flex items-center gap-x-3 lg:gap-x-4 flex-shrink-0 text-lg" v-else-if="authLinks.profile">
          <NuxtLink :to="authLinks.profile.href" class="hover:text-[#0E2B4E] font-medium">{{ authLinks.profile.text }}</NuxtLink>
          <span class="text-gray-300">|</span>
          <a href="#" @click.prevent="handleLogout" class="hover:text-[#0E2B4E] font-medium">{{ authLinks.logout.text }}</a>
          <NuxtLink :to="authLinks.registerProperty.href" class="bg-[#0E2B4E] text-white px-3 py-1.5 rounded-md hover:bg-orange-600 font-medium text-md">
            {{ authLinks.registerProperty.text }}
          </NuxtLink>
        </div>


        <div class="flex items-center gap-3 flex-shrink-0 md:hidden">
          <button aria-label="Open menu" class="md:hidden" @click="toggleMobileMenu">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-7 h-7 text-gray-700">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" />
            </svg>
          </button>
          <NuxtLink v-if="statusLogin" to="/profil" class="relative hover:opacity-80" aria-label="Profil Pengguna">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-8 h-8 text-orange-600">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 6a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0ZM4.501 20.118a7.5 7.5 0 0 1 14.998 0A18.732 18.732 0 0 1 12 22.5c-2.786 0-5.433-.608-7.499-1.688Z" />
            </svg>
          </NuxtLink>
        </div>
      </div>
    </div>

    <transition name="slide-fade">
      <div
        v-if="isMobileMenuOpen"
        class="fixed inset-0 bg-white z-40 flex flex-col pt-4 px-4 pb-4 md:hidden"
      >
        <div class="flex justify-end mb-6">
          <button @click="toggleMobileMenu" aria-label="Close menu" class="text-gray-600 hover:text-gray-900">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-8 h-8">
              <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>

        <nav class="flex flex-col gap-4 text-lg text-[#0e2b4e] mb-6">
          <NuxtLink
            v-for="navLink in mainNavLinks"
            :key="navLink.text"
            :to="navLink.href"
            class="block py-2 hover:bg-gray-100 rounded-md px-3"
            @click="toggleMobileMenu"
          >
            {{ navLink.text }}
          </NuxtLink>
        </nav>

        <div class="flex flex-col gap-3 text-lg" v-if="authLinks.login">
          <NuxtLink :to="authLinks.login.href" class="block py-2 hover:bg-gray-100 rounded-md px-3" @click="toggleMobileMenu">{{ authLinks.login.text }}</NuxtLink>
          <NuxtLink :to="authLinks.register.href" class="block py-2 hover:bg-gray-100 rounded-md px-3" @click="toggleMobileMenu">{{ authLinks.register.text }}</NuxtLink>
          <NuxtLink :to="authLinks.registerProperty.href" class="bg-[#0E2B4E] text-white px-3 py-2 rounded-md hover:bg-orange-600 font-medium text-lg text-center" @click="toggleMobileMenu">
            {{ authLinks.registerProperty.text }}
          </NuxtLink>
        </div>

        <div class="flex flex-col gap-3 text-lg" v-else-if="authLinks.profile">
          <NuxtLink :to="authLinks.profile.href" class="block py-2 hover:bg-gray-100 rounded-md px-3" @click="toggleMobileMenu">{{ authLinks.profile.text }}</NuxtLink>
          <a href="#" @click.prevent="handleLogout(); toggleMobileMenu();" class="block py-2 hover:bg-gray-100 rounded-md px-3">{{ authLinks.logout.text }}</a>
          <NuxtLink :to="authLinks.registerProperty.href" class="bg-[#0E2B4E] text-white px-3 py-2 rounded-md hover:bg-orange-600 font-medium text-lg text-center" @click="toggleMobileMenu">
            {{ authLinks.registerProperty.text }}
          </NuxtLink>
        </div>

        <div class="mt-auto pt-6 border-t border-gray-200">
          <div class="flex items-center justify-center gap-4 text-sm text-[#0e2b4e] mb-4">
            <NuxtLink v-for="link in topRightNavLinks" :key="link.text" :to="link.href" class="flex items-center gap-1 hover:opacity-80">
              <span><img class="w-5 h-5" :src="`/images/icon/${link.icon}.png`" :alt="link.text" /></span>
              <span>{{ link.text }}</span>
            </NuxtLink>
          </div>
          <div class="flex items-center justify-center gap-3">
            <span>Ikuti kami di</span>
            <NuxtLink
              v-for="social in socialLinks"
              :key="social.name"
              :to="social.href"
              target="_blank"
              class="hover:opacity-80"
              :aria-label="social.name"
            >
              <img class="w-5 h-5" :src="`/images/icon/${social.icon.toLowerCase()}.png`" :alt="social.name" />
            </NuxtLink>
          </div>
        </div>
      </div>
    </transition>
  </header>
</template>

<style scoped>
.header-placeholder-scope {
  display: none;
}

/* Transition styles for mobile menu */
.slide-fade-enter-active,
.slide-fade-leave-active {
  transition: all 0.3s ease-out;
}

.slide-fade-enter-from,
.slide-fade-leave-to {
  transform: translateX(100%);
  opacity: 0;
}
</style>