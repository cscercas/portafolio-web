<script setup lang="ts">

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

    <h2 class="playfair-display text-3xl">
      Illustration
    </h2>

    <p class="text-sm leading-7">
      A collection of my digital illustrations.
    </p>

    <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">

        <img src="/images/Manzana.JPG"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Nanami.JPG"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

        <img src="/images/Playa.JPG"
            class="w-full h-auto rounded-md aspect-square object-contain cursor-pointer hover:opacity-90 transition" />

         <img src="/images/Atardecer.JPG"
            class="w-full aspect-square object-cover rounded-md cursor-pointer hover:opacity-90 transition" />

    </div>

  </div>
</template>


<style scoped>

</style>