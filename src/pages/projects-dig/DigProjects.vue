<script setup lang="ts">
import { House } from '@lucide/vue';


</script>

<template>
  <main class="min-h-screen bg-cream text-brown p-8">

    <header class="flex justify-between items-center mb-10">

      <RouterLink to="/" class="flex items-center gap-2 hover:opacity-70">
        <House :size="22" />
        <span>Home</span>
      </RouterLink>

      <span class="text-sm tracking-widest">
        MEL'S LIBRARY
      </span>

    </header>


    <section class="w-full max-w-6xl min-h-162.5 mx-auto grid grid-cols-2
                bg-[#F5EBDD] rounded-lg shadow-xl overflow-hidden">

  <div class="p-12 md:p-16 border-r border-[#B9A58E] flex flex-col justify-center">

    <h1 class="playfair-display text-5xl mb-8">
      Digital Art
    </h1>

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

        <h2 class="playfair-display text-3xl mb-10">
          Contents
        </h2>

        <div class="flex flex-col gap-8">

          <RouterLink
            to="/proyectos-digitales/illustration"
            class="text-lg border-b border-[#B9A58E] pb-4 hover:translate-x-2 transition"
          >
            01 — Illustration
          </RouterLink>

          <RouterLink
            to="/proyectos-digitales/character-design"
            class="text-lg border-b border-[#B9A58E] pb-4 hover:translate-x-2 transition"
          >
            02 — Character Design
          </RouterLink>

          <RouterLink
            to="/proyectos-digitales/fanart"
            class="text-lg border-b border-[#B9A58E] pb-4 hover:translate-x-2 transition"
          >
            03 — Fanart
          </RouterLink>

        </div>

    </div>

</section>
  </main>
</template>


<style scoped>

</style>