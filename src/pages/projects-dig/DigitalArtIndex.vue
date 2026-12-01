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
    </div>
</template>



<style scoped>

</style>