<script setup lang="ts">

</script>

<template>
    <div>
<div class="w-full min-w-0 flex flex-col gap-6">

        <h2 class="playfair-display text-3xl mb-10">
          Contents
        </h2>

        <div class="flex flex-col gap-8">

          <RouterLink
            to="/proyectos-fisicos/drawing"
            class="text-lg border-b border-[#B9A58E] pb-4 hover:translate-x-2 transition"
          >
            01 — Drawing
          </RouterLink>

          <RouterLink
            to="/proyectos-fisicos/painting"
            class="text-lg border-b border-[#B9A58E] pb-4 hover:translate-x-2 transition"
          >
            02 — Painting
          </RouterLink>

          <RouterLink
            to="/proyectos-fisicos/sculpture"
            class="text-lg border-b border-[#B9A58E] pb-4 hover:translate-x-2 transition"
          >
            03 — Sculpture
          </RouterLink>

        </div>

    </div>
    </div>
</template>


<style scoped>

</style>