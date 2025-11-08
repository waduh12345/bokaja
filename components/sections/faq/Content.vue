<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

// --- INTERFACES ---
// Defines the structure for a FAQ category
interface FAQCategory {
  id: number;
  title: string;
  icon: string; // Icon for the category
  filterTag?: string; // Tag used for filtering
}

// Defines the structure for a single FAQ item
interface FAQItem {
  id: number;
  question: string;
  answer: string;
  isOpen: boolean; // Controls the accordion state
  tags?: string[]; // Tags for filtering, linking to a category
}

// --- STATE MANAGEMENT ---
const searchQueryFaq = ref('');
const faqCategories = ref<FAQCategory[]>([]);
const faqs = ref<FAQItem[]>([]);
const selectedCategoryTag = ref<string | null>(null);
const isLoading = ref(true); // To show a loading state while fetching data
const error = ref<string | null>(null); // To store any potential error messages

// --- HELPER FUNCTIONS ---
/**
 * Removes HTML tags and decodes common HTML entities from a string.
 * @param html The HTML string to clean.
 * @returns A clean text string.
 */
const stripHtml = (html: string | null): string => {
  if (!html) return '';
  // Use a temporary DOM element to decode entities and get text content
  const tempDiv = document.createElement('div');
  tempDiv.innerHTML = html;
  return (tempDiv.textContent || tempDiv.innerText || "").trim();
};


// --- API DATA FETCHING ---
/**
 * Fetches FAQ categories and their corresponding FAQ items from the API.
 */
const fetchFaqData = async () => {
  isLoading.value = true;
  error.value = null;
  try {
    const response = await fetch('https://cms.bookaja.com/api/v1/web/faq-categories');
    if (!response.ok) {
      throw new Error('Failed to fetch data from the server.');
    }
    const apiResponse = await response.json();
    const apiData = apiResponse.data.data;

    const loadedCategories: FAQCategory[] = [];
    const loadedFaqs: FAQItem[] = [];
    
    // Predefined icons for categories, as the API doesn't provide them
    const categoryIcons = ["💡", "👤", "💳", "📱", "🛠️", "ℹ️"];

    apiData.forEach((category: any, index: number) => {
      // Map API category to our FAQCategory interface
      loadedCategories.push({
        id: category.id,
        title: category.name,
        icon: categoryIcons[index % categoryIcons.length], // Assign an icon from the list
        filterTag: category.slug,
      });

      // Map nested FAQs to our FAQItem interface
      if (category.faqs && Array.isArray(category.faqs)) {
        category.faqs.forEach((faq: any) => {
          loadedFaqs.push({
            id: faq.id,
            question: faq.title,
            answer: stripHtml(faq.description), // Clean the HTML from the answer
            isOpen: false,
            tags: [category.slug], // Use the category slug as a tag for filtering
          });
        });
      }
    });

    faqCategories.value = loadedCategories;
    faqs.value = loadedFaqs;

  } catch (e: any) {
    console.error("Error fetching FAQ data:", e);
    error.value = "Sorry, we couldn't load the FAQs. Please try again later.";
  } finally {
    isLoading.value = false;
  }
};

// --- LIFECYCLE HOOKS ---
// Fetch data when the component is first mounted
onMounted(() => {
  fetchFaqData();
});

// --- COMPUTED PROPERTIES ---
/**
 * Filters FAQs based on the selected category and the search query.
 * The filtering is reactive and updates automatically when dependencies change.
 */
const filteredFaqs = computed(() => {
  let items = faqs.value;

  // 1. Filter by the selected category tag
  if (selectedCategoryTag.value) {
    items = items.filter(faq => faq.tags?.includes(selectedCategoryTag.value!));
  }

  // 2. Filter by the search query
  if (searchQueryFaq.value.trim() !== "") {
    const searchTerm = searchQueryFaq.value.toLowerCase();
    items = items.filter(
      (faq) =>
        faq.question.toLowerCase().includes(searchTerm) ||
        faq.answer.toLowerCase().includes(searchTerm)
    );
  }
  return items;
});

// --- METHODS ---
/**
 * Toggles the selected state of a category.
 * @param category The category object that was clicked.
 */
const selectCategory = (category: FAQCategory) => {
  if (selectedCategoryTag.value === category.filterTag) {
    selectedCategoryTag.value = null; // Deselect if the same category is clicked again
  } else {
    selectedCategoryTag.value = category.filterTag || null;
  }
  searchQueryFaq.value = ''; // Reset search query when a category is selected
};

/**
 * Toggles the open/closed state of an FAQ item.
 * It finds the correct FAQ in the original `faqs` array to ensure state is preserved
 * even when the list is filtered.
 * @param index The index of the FAQ in the `filteredFaqs` array.
 */
const toggleFaq = (index: number) => {
  const faqIdToToggle = filteredFaqs.value[index]?.id;
  if (faqIdToToggle !== undefined) {
    const originalFaq = faqs.value.find(f => f.id === faqIdToToggle);
    if (originalFaq) {
      originalFaq.isOpen = !originalFaq.isOpen;
    }
  }
};
</script>

<template>
  <section class="py-8 md:py-12">
    <AtomsContainer>
      <h2 class="text-2xl md:text-3xl font-semibold text-left text-gray-800 dark:text-gray-800 mb-8">
        Pilih Kategori Bantuan
      </h2>
      <div v-if="isLoading" class="text-center py-5 text-gray-500">
        Memuat kategori...
      </div>
      <div v-else-if="error" class="text-center py-5 text-red-500">
        {{ error }}
      </div>
      <div v-else class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4 md:gap-6">
        <div
          v-for="category in faqCategories"
          :key="category.id"
          @click="selectCategory(category)"
          :class="[
            'flex items-center p-4 border rounded-lg shadow-sm cursor-pointer transition-all duration-200 ease-in-out hover:shadow-md hover:border-blue-500 dark:border-gray-700 dark:hover:border-blue-400',
            selectedCategoryTag === category.filterTag ? 'bg-blue-50 border-blue-500 dark:bg-blue-900/30 dark:border-blue-400' : 'bg-white dark:bg-gray-50'
          ]"
        >
          <span class="text-2xl mr-3">{{ category.icon }}</span>
          <span class="text-sm md:text-base font-medium text-gray-700 dark:text-gray-700">{{ category.title }}</span>
        </div>
      </div>
    </AtomsContainer>
  </section>

  <section class="pt-4 md:pt-8 pb-12">
    <AtomsContainer>
      <h2 class="text-2xl md:text-3xl font-semibold text-left text-gray-800 dark:text-gray-800 mb-8">
        Frequently Asked Questions
      </h2>
      <div class="relative">
        <div class="mx-auto">
           <div v-if="isLoading" class="text-center py-10 text-gray-500">
            <p class="text-lg">Memuat FAQ...</p>
          </div>
          <div v-else-if="filteredFaqs.length > 0">
            <div v-for="(faq, index) in filteredFaqs" :key="faq.id" class="mb-4 animate-fade-in" :style="{ animationDelay: `${index * 0.05}s` }">
              <div class="border border-box-border dark:border-gray-700 rounded-xl shadow-sm overflow-hidden">
                <button
                  @click="toggleFaq(index)"
                  class="w-full flex justify-between items-center p-4 md:p-5 text-left bg-white dark:bg-white hover:bg-gray-50 dark:hover:bg-gray-50 transition-colors duration-200"
                >
                  <h3 class="text-base md:text-lg font-semibold text-black dark:text-black">
                    {{ faq.question }}
                  </h3>
                  <svg
                    xmlns="http://www.w3.org/2000/svg"
                    class="h-5 w-5 text-black dark:text-gray-400 transform transition-transform duration-300"
                    :class="{ 'rotate-180': faq.isOpen }"
                    viewBox="0 0 20 20"
                    fill="currentColor"
                  >
                    <path
                      fill-rule="evenodd"
                      d="M5.293 7.293a1 1 0 011.414 0L10 10.586l3.293-3.293a1 1 0 111.414 1.414l-4 4a1 1 0 01-1.414 0l-4-4a1 1 0 010-1.414z"
                      clip-rule="evenodd"
                    />
                  </svg>
                </button>
                <div
                  v-if="faq.isOpen"
                  class="p-4 md:p-5 bg-gray-50 dark:bg-gray-50 border-t border-box-border"
                >
                  <p class="text-gray-700 dark:text-gray-700 text-sm md:text-base leading-relaxed whitespace-pre-line">
                    {{ faq.answer }}
                  </p>
                </div>
              </div>
            </div>
          </div>
          <div v-else-if="!error" class="text-center py-10 text-gray-500 dark:text-gray-400">
            <p class="text-lg">No FAQs found for "<span class="font-semibold">{{ searchQueryFaq || (selectedCategoryTag ? faqCategories.find(c=>c.filterTag === selectedCategoryTag)?.title : 'this category') }}</span>".</p>
            <p class="mt-2">Try another keyword or category.</p>
          </div>
        </div>
      </div>
    </AtomsContainer>
  </section>
</template>

<style scoped>
/* whitespace-pre-line ensures that newline characters in the answer string are rendered as line breaks */
.whitespace-pre-line {
  white-space: pre-line;
}

/* A simple fade-in animation for a nicer loading effect */
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in {
  animation: fade-in 0.4s ease-out forwards;
  opacity: 0; /* Start hidden to allow animation to play */
}
</style>