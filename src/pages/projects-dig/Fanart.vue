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


  </div>
</template>

<style scoped>

</style>