<script setup lang="ts">
import { House } from '@lucide/vue';


</script>

<template>
  <div class="min-h-screen bg-cream text-brown">

    <!-- HEADER -->
    <header class="flex justify-between items-center px-6 md:px-8 py-5 border-b border-[#75513D]/30">

      <RouterLink
        to="/"
        class="flex items-center gap-2 hover:opacity-70 transition"
      >
        <House :size="22" />
        <span class="text-sm">Home</span>
      </RouterLink>

      <span class="text-sm tracking-widest">
        COMMISSIONS
      </span>

    </header>

    
    <main class="max-w-5xl mx-auto px-6 py-12 md:py-16">

      <h1 class="playfair-display text-4xl md:text-5xl text-center mb-4">
        Commissions
      </h1>

      <p class="text-center text-sm tracking-widest mb-12 text-[#75513D]">
        ARTWORK & CUSTOM ORDERS
      </p>

      <!-- AQUÍ IREMOS AÑADIENDO LAS SECCIONES -->

    </main>

  </div>
</template>

<style scoped>

</style>