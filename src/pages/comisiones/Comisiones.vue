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

    <section class="max-w-3xl mx-auto text-center mb-16">

    <h2 class="playfair-display text-2xl mb-5">
        Let's create something together!
    </h2>

    <p class="text-sm leading-8 text-[#75513D]">
        I'm currently open to custom artwork commissions.
        If you have an idea in mind, feel free to explore my
        services and send me a request!
    </p>

    </section>


    <!-- AVAILABLE SERVICES -->
    <section class="mb-20">

    <div class="text-center mb-10">
        <h2 class="playfair-display text-3xl mb-3">
        Available Services
        </h2>

        <p class="text-sm text-[#75513D]">
        Choose the type of artwork you'd like to commission.
        </p>
    </div>

    
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

        <div class="bg-[#F5EBDD] rounded-lg overflow-hidden shadow-md">
        <img
            src="/images/Zeli.JPG"
            alt="Portrait commission example"
            class="w-full aspect-4/3 object-cover"
        />

        <div class="p-5">
            <h3 class="playfair-display text-xl mb-2">
            Portrait
            </h3>

            <p class="text-sm leading-6 text-[#75513D] mb-4">
            An illustration from the chest up.
            </p>

            <p class="text-sm font-medium">
            Starting at €5
            </p>
        </div>
        </div>

       
        <div class="bg-[#F5EBDD] rounded-lg overflow-hidden shadow-md">
        <img
            src="/images/Atardecer.JPG"
            alt="Half body commission example"
            class="w-full aspect-4/3 object-cover"
        />

        <div class="p-5">
            <h3 class="playfair-display text-xl mb-2">
            Half Body
            </h3>

            <p class="text-sm leading-6 text-[#75513D] mb-4">
            An illustration of the upper half of the figure.
            </p>

            <p class="text-sm font-medium">
            Starting at €7
            </p>
        </div>
        </div>

        
        <div class="bg-[#F5EBDD] rounded-lg overflow-hidden shadow-md">
        <img
            src="/images/Brymina.JPG"
            alt="Full body commission example"
            class="w-full aspect-4/3 object-cover object-[center_20%]"
        />

        <div class="p-5">
            <h3 class="playfair-display text-xl mb-2">
            Full Body
            </h3>

            <p class="text-sm leading-6 text-[#75513D] mb-4">
            A complete character illustration, from head to toe.
            </p>

            <p class="text-sm font-medium">
            Starting at €10
            </p>
        </div>
        </div>

    </div>

    </section>



    </main>

  </div>
</template>

<style scoped>

</style>