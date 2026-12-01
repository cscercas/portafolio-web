<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { X } from '@lucide/vue';

const selectedImage = ref<{
  src: string
  title: string
  technique: string
  year: string
  dimensions: string
} | null>(null)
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

    <h2 class="playfair-display text-3xl">Drawing</h2>

    <p class="text-sm leading-7">
      A collection of my traditional drawings and sketches. Click on the images for a closer look!
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Mujer.JPG"
            alt="Drawing"
            @click="selectedImage = {
              src: '/images/Mujer.JPG',
              title: 'Estudio de mujer',
              technique: 'Conté, white pencil',
              year: '2025',
              dimensions: '21 x 29,7 cm'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Torso.JPG"
            alt="Drawing"
            @click="selectedImage = {
              src: '/images/Torso.JPG',
              title: 'Estudio de color',
              technique: 'Acrylic markers',
              year: '2026',
              dimensions: '22,9 x 30,5 cm'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Limones.JPG"
            alt="Drawing"
            @click="selectedImage = {
              src: '/images/Limones.JPG',
              title: 'Limones',
              technique: 'Pointillism, ink',
              year: '2022',
              dimensions: '29,7 x 42 cm'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


         <img src="/images/Cafe.JPG"
            alt="Drawing"
            @click="selectedImage = {
              src: '/images/Cafe.JPG',
              title: 'Café',
              technique: 'Conté, white pencil, sanguine',
              year: '2022',
              dimensions: '29,7 x 42 cm'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

    </div>
   
    <div
        v-if="selectedImage"
        class="fixed inset-0 z-50 bg-brown/85 backdrop-blur-sm flex items-center justify-center p-4 overflow-y-auto"
        @click="selectedImage = null"
        >
        <div
            class="relative w-full max-w-3xl bg-[#F5EBDD] rounded-lg shadow-2xl p-5 md:p-8 my-auto"
            @click.stop
        >
        
            <Button
            class="absolute top-4 right-4 w-10 h-10 flex items-center justify-center rounded-full bg-cream text-[#75513D] hover:bg-[#B9A58E] hover:scale-110 transition"
            @click="selectedImage = null"
            >
            <X :size="22" />
            </Button>


            <img
            :src="selectedImage.src"
            class="w-full max-h-[60vh] object-contain rounded-md"
            />


            <div class="mt-6 border-t border-[#B9A58E] pt-5">

            <h2 class="playfair-display text-2xl text-brown mb-4">
                {{ selectedImage.title }}
            </h2>

            <p class="text-xs tracking-widest text-[#75513D] mb-4">
                TECHNICAL INFORMATION
            </p>

            <div class="grid grid-cols-2 gap-y-3 text-sm text-brown">

                <span class="font-medium">Technique</span>
                <span>{{ selectedImage.technique }}</span>

                <span class="font-medium">Year</span>
                <span>{{ selectedImage.year }}</span>

                <span class="font-medium">Dimensions</span>
                <span>{{ selectedImage.dimensions }}</span>

            </div>
            </div>
        </div>
    </div>
  </div>
</template>

<style scoped>

</style>