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

    <h2 class="playfair-display text-3xl">Painting</h2>

    <p class="text-sm leading-7">
      A selection of my traditional paintings and colour studies. Click on the images for a closer look!
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

       <img
        src="/images/Piernas.JPG"
        alt="Painting"
        class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition"
        @click="selectedImage = {
            src: '/images/Piernas.JPG',
            title: 'Estudio de piernas',
            technique: 'Acrylic on DM',
            year: '2025',
            dimensions: '50 x 70 cm'
        }"
        />


        <img src="/images/Azul.JPG"
            alt="Painting"
            @click="selectedImage = {
              src: '/images/Azul.JPG',
              title: 'Campos de color',
              technique: 'Acrylic on canvas',
              year: '2026',
              dimensions: '100 x 81 cm'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


        <img src="/images/Flores.JPG"
            alt="Painting"
            @click="selectedImage = {
              src: '/images/Flores.JPG',
              title: 'Estudio de automatismo',
              technique: 'Acrylic on canvas',
              year: '2026',
              dimensions: '20 x 20 cm'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />


         <img src="/images/Arbol.JPG"
            alt="Painting"
            @click="selectedImage = {
              src: '/images/Arbol.JPG',
              title: 'Árbol de Mondrian',
              technique: 'Acrylic on plywood',
              year: '2026',
              dimensions: '61 x 50 cm'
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