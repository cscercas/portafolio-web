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
      to="/proyectos-digitales"
      class="flex items-center gap-2 text-sm text-[#75513D] hover:opacity-60 transition"
    >
      <span>←</span>
      <span>Back to contents</span>
    </RouterLink>

    <h2 class="playfair-display text-3xl">Character Design</h2>

    <p class="text-sm leading-7">
      A collection of my original characters and character design projects. Click on the images for a closer look!
    </p>

   <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Pony.JPG"
            alt="Digital illustration"
            @click="selectedImage = {
                src: '/images/Pony.JPG',
                title: 'Ponysona design',
                technique: 'Digital illustration',
                year: '2026',
                dimensions: '2000 x 2000 px'
            }"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Drow.JPG"
            alt="Digital illustration"
            @click="selectedImage = {
                src: '/images/Drow.JPG',
                title: 'Drow design',
                technique: 'Digital illustration',
                year: '2025',
                dimensions: '2465 x 2465 px'
            }"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Neve.JPG"
            alt="Digital illustration"
            @click="selectedImage = {
                src: '/images/Neve.JPG',
                title: 'Bunny character concept',
                technique: 'Digital illustration',
                year: '2023',
                dimensions: '3072 x 3072 px'
            }"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

         <img src="/images/Nicole.JPG"
            alt="Digital illustration"
            @click="selectedImage = {
                src: '/images/Nicole.JPG',
                title: 'Character design',
                technique: 'Digital illustration',
                year: '2024',
                dimensions: '4000 x 4000 px'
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