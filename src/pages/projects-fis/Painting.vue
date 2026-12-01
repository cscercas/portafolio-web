<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { X } from '@lucide/vue';

const selectedImage = ref<string | null>(null)

</script>

<template>
  <div class="flex flex-col gap-6">
    <RouterLink
      to="/proyectos-fisicos"
      class="flex items-center gap-2 text-sm text-[#75513D] hover:opacity-60 transition"
    >
      <span>←</span>
      <span>Back to contents</span>
    </RouterLink>

    <h2 class="playfair-display text-3xl">Painting</h2>

    <p class="text-sm leading-7">
      A selection of my traditional paintings and colour studies. Click on the images for a closer look!
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Piernas.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Piernas.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Azul.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Azul.JPG'"
           class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Flores.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Flores.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


         <img src="/images/Arbol.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Arbol.JPG'"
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