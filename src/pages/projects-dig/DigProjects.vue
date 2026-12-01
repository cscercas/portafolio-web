<script setup lang="ts">
import { House } from '@lucide/vue';


</script>

<template>
  <main class="min-h-screen bg-cream text-brown p-8">

    <header class="flex justify-between items-center mb-10 px-8 py-5 border-b border-[#75513D]/30">

      <RouterLink to="/" class="flex items-center gap-2 hover:opacity-70">
        <House :size="22" />
        <span>Home</span>
      </RouterLink>

      <span class="text-sm tracking-widest">
        DIGITAL ART ⋆˚꩜｡
      </span>

    </header>

    <section class="w-full max-w-6xl min-h-162.5 mx-auto grid grid-cols-2
                bg-[#F5EBDD] rounded-lg shadow-xl overflow-hidden">

  <div class="p-12 md:p-16 border-r border-[#B9A58E] flex flex-col justify-center">

    <h1 class="playfair-display text-5xl mb-8">
      Digital Art
    </h1>

    <div class="flex items-center gap-3 mb-8">
    <div class="h-px flex-1 bg-sage"></div>
    <span class="text-dustyblue">·༻𐫱༺·</span>
    <div class="h-px flex-1 bg-sage"></div>
    </div>

    <p class="text-base leading-8">
      Welcome to my digital art collection.
      Here you can explore my illustrations,
      character designs and creative projects.
    </p>

    <p class="text-sm italic mt-16">
      ✦  Choose the page you want to explore...
    </p>

  </div>

  <div class="p-12 md:p-16 flex flex-col justify-center">
        <RouterView />
      </div>
   

</section>
  </main>
</template>


<style scoped>

</style>