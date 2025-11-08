
<template>
    <h2 class="text-2xl md:text-5xl text-[#0E2B4E] dark:text-[#0E2B4E] font-bold">
        {{ texte }}
    </h2>
</template>
<script lang="ts" setup>
const { texte } = defineProps<{texte:string}>()
</script>