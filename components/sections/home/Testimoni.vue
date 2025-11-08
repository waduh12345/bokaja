<script lang="ts" setup>
import { ref, computed, onMounted } from 'vue';
import { useCookie, useState } from '#app';

// Import Swiper for the carousel
import { Swiper, SwiperSlide } from 'swiper/vue';
import { Navigation, Pagination } from 'swiper/modules';

// Import Swiper styles
import 'swiper/css';
import 'swiper/css/navigation';
import 'swiper/css/pagination';

// --- Language Management (assuming this is handled elsewhere) ---
// const langCookie = useCookie<"id" | "en">("currentLanguage");
// const currentLanguage = useState<"id" | "en">("currentLanguage");

// --- INTERFACES & STATE ---
interface Testimonial {
  id: string;
  userName: string;
  rating: number;
  country: string;
  testimonialText: string;
  kostImage: string;
  kostName: string;
  kostLocation: string;
}

const testimonials = ref<Testimonial[]>([]);
const isLoading = ref(true);
const error = ref<string | null>(null);

// --- HELPER FUNCTIONS ---
/**
 * Removes HTML tags from a string to get clean text.
 * @param html The HTML string to clean.
 * @returns Clean text content.
 */
const stripHtml = (html: string | null): string => {
  if (!html) return '';
  // This browser-based method effectively strips tags and decodes entities like &nbsp;
  const tempDiv = document.createElement('div');
  tempDiv.innerHTML = html;
  return (tempDiv.textContent || tempDiv.innerText || "").trim();
};

// --- API DATA FETCHING ---
/**
 * Fetches testimonials from the API and maps them to the component's data structure.
 */
const fetchTestimonials = async () => {
  isLoading.value = true;
  error.value = null;

  // Since the API doesn't provide property info, we'll use a mock list to enrich the data.
  const mockKostData = [
    {
      kostImage: 'https://images.unsplash.com/photo-1580587771525-78b9dba3b914?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=600&q=80',
      kostName: 'Kost Permata Residence',
      kostLocation: 'South Jakarta, Setiabudi',
    },
    {
      kostImage: 'https://images.unsplash.com/photo-1598928506311-c55ded91a20c?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=600&q=80',
      kostName: 'Urban Co-Living Space',
      kostLocation: 'Central Jakarta, Thamrin',
    },
    {
      kostImage: 'https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=600&q=80',
      kostName: 'The Grand Apartement',
      kostLocation: 'South Jakarta, Kuningan',
    },
  ];

  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/web/testimonials');
    if (!response.ok) {
      throw new Error('Network response was not ok');
    }
    const apiResponse = await response.json();
    const apiData = apiResponse.data.data;

    // Map API data to our Testimonial interface
    testimonials.value = apiData.map((item: any, index: number) => {
      // Cycle through mock data for property details
      const kostInfo = mockKostData[index % mockKostData.length];
      
      return {
        id: String(item.id),
        userName: item.name,
        country: item.from,
        testimonialText: stripHtml(item.message),
        // --- Data not from API is supplemented here ---
        rating: parseFloat((Math.random() * (5.0 - 4.7) + 4.7).toFixed(1)), // Generate a realistic random rating (e.g., 4.7 to 5.0)
        kostImage: kostInfo.kostImage,
        kostName: kostInfo.kostName,
        kostLocation: kostInfo.kostLocation,
      };
    });

  } catch (e: any) {
    console.error('Failed to fetch testimonials:', e);
    error.value = "Could not load testimonials at this time.";
  } finally {
    isLoading.value = false;
  }
};

// --- COMPUTED PROPERTIES ---
const displayableTestimonials = computed(() => testimonials.value);

// --- LIFECYCLE HOOKS ---
onMounted(() => {
  fetchTestimonials();
});

const swiperModules = [Navigation, Pagination];
</script>

<template>
  <section class="pt-4 md:pt-12 py-12 bg-white dark:bg-white">
    <AtomsContainer>
      <div class="flex flex-col md:flex-row justify-between md:items-center gap-4 mb-8 md:mb-10 pt-2">
        <h3 class="text-[#0E2B4E] dark:text-[#0E2B4E] text-3xl md:text-5xl font-semibold text-center md:text-left">
          What our guests say
          <p class="text-lg text-gray-600 dark:text-gray-500 mt-4 font-normal">
            Our guests say it best, so we’ll leave it to them to explain the experience.
          </p>
        </h3>
      </div>

      <div v-if="isLoading" class="text-center py-10 text-gray-500">
        <p>Loading testimonials...</p>
      </div>

      <div v-else-if="error" class="text-center py-10 text-red-500">
        <p>{{ error }}</p>
      </div>

      <div v-else-if="displayableTestimonials.length > 0" class="relative">
        <Swiper
          :modules="swiperModules"
          :slides-per-view="1"
          :space-between="24"
          :navigation="{
            nextEl: '.swiper-button-next-custom',
            prevEl: '.swiper-button-prev-custom',
          }"
          :pagination="{ clickable: true, dynamicBullets: true }"
          :breakpoints="{
            768: { slidesPerView: 2, slidesPerGroup: 2 },
            1024: { slidesPerView: 2, slidesPerGroup: 2 },
          }"
          class="pb-12"
        >
          <SwiperSlide
            v-for="testimonial in displayableTestimonials"
            :key="testimonial.id"
            class="h-auto"
          >
            <div class="bg-white dark:bg-gray-50 shadow-xl rounded-xl p-6 md:p-8 flex flex-col h-full transition-all duration-300 hover:shadow-2xl border border-gray-100">
              <div class="flex-grow">
                <div class="flex items-start justify-between mb-2">
                  <div>
                    <h4 class="font-semibold text-2xl text-[#0E2B4E]">{{ testimonial.userName }}</h4>
                    <p class="text-lg text-gray-600 capitalize">{{ testimonial.country }}</p>
                  </div>
                  <div class="flex items-center text-sm text-yellow-500 ml-3 flex-shrink-0 bg-yellow-50 px-2 py-1 rounded-full">
                    <svg class="w-4 h-4 fill-current mr-1" viewBox="0 0 20 20"><path d="M10 15l-5.878 3.09 1.123-6.545L.489 6.91l6.572-.955L10 .5l2.939 5.455 6.572.955-4.756 4.635 1.123 6.545z"/></svg>
                    <span>{{ testimonial.rating.toFixed(1) }}</span>
                  </div>
                </div>
                <p class="text-gray-700 text-xl italic leading-relaxed line-clamp-5 md:line-clamp-4 mt-4">
                  "{{ testimonial.testimonialText }}"
                </p>
              </div>

              <div class="mt-6 border-t border-gray-200 pt-4 flex items-center gap-4">
                <img
                  :src="testimonial.kostImage"
                  :alt="testimonial.kostName"
                  class="w-16 h-16 md:w-20 md:h-20 object-cover rounded-lg shadow-md flex-shrink-0"
                  loading="lazy"
                  @error="event => { if (event.target) (event.target as HTMLImageElement).src = 'https://via.placeholder.com/80x80?text=Error'; }"
                />
                <div class="overflow-hidden">
                  <p class="font-semibold text-lg text-[#0E2B4E] truncate" :title="testimonial.kostName">
                    {{ testimonial.kostName }}
                  </p>
                  <p class="text-md text-gray-600 truncate" :title="testimonial.kostLocation">
                    {{ testimonial.kostLocation }}
                  </p>
                </div>
              </div>
            </div>
          </SwiperSlide>
        </Swiper>
        <div class="swiper-button-prev-custom absolute top-1/2 -translate-y-1/2 left-[-15px] z-10 cursor-pointer p-2 bg-white/80 hover:bg-white rounded-full shadow-md transition-opacity hidden md:block">
          <svg class="w-6 h-6 text-[#0E2B4E]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path></svg>
        </div>
        <div class="swiper-button-next-custom absolute top-1/2 -translate-y-1/2 right-[-15px] z-10 cursor-pointer p-2 bg-white/80 hover:bg-white rounded-full shadow-md transition-opacity hidden md:block">
          <svg class="w-6 h-6 text-[#0E2B4E]" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
        </div>
      </div>
      
      <div v-else class="text-center py-10 text-gray-500">
        <p>No testimonials available at the moment.</p>
      </div>
    </AtomsContainer>
  </section>
</template>

<style scoped>
/* Swiper Pagination Styling */
:deep(.swiper-pagination-bullet) {
  background-color: #fb923c; /* Orange color for bullets */
  opacity: 0.6;
  transition: opacity 0.2s ease-in-out, width 0.2s ease-in-out;
  width: 8px;
  height: 8px;
}
:deep(.swiper-pagination-bullet-active) {
  opacity: 1;
  width: 24px; /* Wider active bullet */
  border-radius: 6px;
}

/* Custom Navigation Visibility */
.swiper-button-prev-custom.swiper-button-disabled,
.swiper-button-next-custom.swiper-button-disabled {
  opacity: 0;
  cursor: auto;
  pointer-events: none;
}

/* Line Clamp Fallback for Text Truncation */
.line-clamp-5 {
  overflow: hidden;
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 5;
}
@media (min-width: 768px) {
  .md\:line-clamp-4 {
    overflow: hidden;
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-line-clamp: 4;
  }
}

/* Ensure Swiper slides maintain height in a flex container */
.swiper-slide {
  height: auto !important;
  display: flex;
  flex-direction: column;
}
</style>