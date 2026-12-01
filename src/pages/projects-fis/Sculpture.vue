<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { X } from '@lucide/vue';

const selectedImage = ref<string | null>(null)
</script>

<template>
  <div class="flex flex-col gap-6">
    <RouterLink
      to="/fisical-projects"
      class="flex items-center gap-2 text-sm text-[#75513D] hover:opacity-60 transition"
    >
      <span>←</span>
      <span>Back to contents</span>
    </RouterLink>

    <h2 class="playfair-display text-3xl">Sculpture</h2>

    <p class="text-sm leading-7">
      A collection of my sculptural projects and experiments with materials and space. Click on the images for a closer look!
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Venezuela.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Venezuela.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Transversal.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Transversal.JPG'"
           class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Cinta.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Cinta.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


         <img src="/images/Cigarro.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Cigarro.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

    </div>

    <div
        v-if="selectedImage"
        class="fixed inset-0 z-50 bg-black/80 flex items-center justify-center p-4"
        @click="selectedImage = null"
        >
        <Button
            class="absolute top-6 right-6 w-10 h-10 flex items-center justify-center rounded-full bg-[#F5EBDD] text-[#75513D] text-2xl shadow-md hover:bg-cream hover:scale-110 transition duration-200"
            @click="selectedImage = null"
        >
           <X :size="22" />
        </Button>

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