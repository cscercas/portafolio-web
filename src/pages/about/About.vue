<script setup lang="ts">
import { House } from '@lucide/vue';


</script>

<template>
  <main class="min-h-screen bg-cream text-brown p-8">

    <header class="flex justify-between items-center px-8 py-5 border-b border-[#75513D]/30">

    <RouterLink to="/" class="flex items-center gap-2 hover:opacity-70 transition">
    <House :size="22"  />
    <span class="text-sm">Home</span>
    </RouterLink>

    <span class="text-sm tracking-widest">
        ABOUT ME ˖᯽ ݁˖
    </span>

    </header>

    <h1 class="playfair-display text-4xl text-center mb-10">
      About the Author
    </h1>

    <section class="grid grid-cols-1 md:grid-cols-2 gap-10 max-w-5xl mx-auto">

      <!-- Introduction -->
      <div class="flex flex-col justify-center gap-4">
        <h2 class="playfair-display text-3xl">
          Hello, I'm Mel!
        </h2>

        <p>
          I enjoy connecting with a community and sharing my love for creativity through my art.
            My practice ranges from illustration to concept art, and I’ve been drawing for as long as I can remember. I’m constantly inspired by the media I consume — series, cartoons, films, and online artists — which allows my work to remain diverse and emotionally driven. Rather than limiting myself to a single theme or aesthetic, I create intuitively, following what resonates with me in the moment.
            Digital art is my primary medium, although I also work traditionally. I particularly enjoy experimenting with brushes and textures to give each piece its own atmosphere and personality. Much of my work focuses on character creation — whether designing original characters or reinterpreting existing ones through my own visual language and perspective.
            Connection is central to my process. When creating fan art or commissions, I actively seek feedback to better understand my audience and refine how I communicate ideas visually. My goal is to create characters and imagery that people can engage with, relate to, and find meaningful.
            I’m deeply inspired by artists who share their work openly, and that sense of shared creativity continues to motivate me. Ultimately, I hope to build a body of work that resonates with others and brings the same sense of excitement and connection that inspires me to create.

        </p>

      </div>

      <!-- Image -->
      <div class="flex justify-center">
        <div class="w-full h-full bg-rose rounded-lg">
          <img src="/images/Zelista.PNG" alt="About Me" class="w-full h-full object-cover rounded-lg" />
        </div>
      </div>

    </section>

  </main>
</template>

<style scoped>

</style>