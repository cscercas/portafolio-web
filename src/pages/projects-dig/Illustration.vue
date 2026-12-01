<script setup lang="ts">
import { ref } from 'vue'

const selectedImage = ref<string | null>(null)
</script>
<template>
  <div class="flex flex-col gap-6">

    <RouterLink
      to="/proyectos-digitales"
      class="flex items-center gap-2 text-sm text-[#75513D] hover:opacity-60 transition"
    >
      <span>←</span>
      <span>Back to contents</span>
    </RouterLink>

    <h2 class="playfair-display text-3xl">
      Illustration
    </h2>

    <p class="text-sm leading-7">
      A collection of some illustrations. Click on the images for a closer look!
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Manzana.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Manzana.JPG'"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Nanami.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Nanami.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Playa.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Playa.JPG'"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

         <img src="/images/Atardecer.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Atardecer.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

    </div>

    <div
        v-if="selectedImage"
        class="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4"
        @click="selectedImage = null"
        >
        <button
            class="absolute top-5 right-6 text-white text-3xl"
            @click="selectedImage = null"
        >
            ×
        </button>

        <img
            :src="selectedImage"
            class="max-w-[90vw] max-h-[85vh] object-contain rounded-md"
            @click.stop
        />
    </div>

  </div>
</template>


<style scoped>

</style>