<script setup lang="ts">
import { ref } from 'vue'
import { Button } from '@/components/ui/button'
import { X } from '@lucide/vue';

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

    <h2 class="playfair-display text-3xl">Fanart</h2>

    <p class="text-sm leading-7">
      A selection of fanart inspired by my favourite games, characters and media.
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Elsa.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Elsa.JPG'"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Pinkiepie.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/Pinkiepie.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

        <img src="/images/ShangTsung.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/ShangTsung.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

         <img src="/images/HomicidalLiu.JPG"
            alt="Digital illustration"
            @click="selectedImage = '/images/HomicidalLiu.JPG'"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

    </div>

  </div>
</template>

<style scoped>

</style>