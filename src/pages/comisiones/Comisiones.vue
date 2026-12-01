<script setup lang="ts">
import { House, X } from '@lucide/vue';
import { ref } from 'vue'

const selectedService = ref<string | null>(null)

</script>

<template>
  <div class="min-h-screen bg-cream text-brown">

    <header class="flex justify-between items-center px-6 md:px-8 py-5 border-b border-[#75513D]/30">

      <RouterLink
        to="/"
        class="flex items-center gap-2 hover:opacity-70 transition"
      >
        <House :size="22" />
        <span class="text-sm">Home</span>
      </RouterLink>

      <span class="text-sm tracking-widest">
        COMMISSIONS ⋆˙⟡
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


    <section class="mb-20">

    <div class="text-center mb-10">
        <h2 class="playfair-display text-3xl mb-3">
        Available Services
        </h2>

        <p class="text-sm text-[#75513D]">
        Choose the type of artwork you're interested in and check out the details of each service.
        </p>
    </div>

    
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">

        <div 
         @click="selectedService = 'portrait'"
        class="bg-[#F5EBDD] rounded-lg overflow-hidden shadow-md cursor-pointer hover:-translate-y-1 transition duration-300"
        >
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

       
        <div  
        @click="selectedService = 'half-body'"
        class="bg-[#F5EBDD] rounded-lg overflow-hidden shadow-md cursor-pointer hover:-translate-y-1 transition duration-300"
        >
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

        
        <div  
        @click="selectedService = 'full-body'"
        class="bg-[#F5EBDD] rounded-lg overflow-hidden shadow-md cursor-pointer hover:-translate-y-1 transition duration-300"
        >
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

    <div v-if="selectedService === 'portrait'">
    
    
    
        <div
        v-if="selectedService === 'portrait'"
        class="fixed inset-0 z-50 bg-brown/80 backdrop-blur-sm flex items-center justify-center p-4"
        @click="selectedService = null"
        >
        <div
            class="relative bg-cream text-brown w-full max-w-2xl max-h-[85vh] overflow-y-auto rounded-lg shadow-2xl p-8 md:p-10"
            @click.stop
        >
            
            <Button
            @click="selectedService = null"
            class="absolute top-4 right-5 text-2xl hover:opacity-60 transition"
            >
            <X :size="22" />
            </Button>

            <h2 class="playfair-display text-3xl mb-4">
            Portrait
            </h2>

            <p class="text-sm leading-7 text-[#75513D] mb-8">
            A detailed portrait of your favourite character or original character. The illustration is from the chest up.
            </p>

            
            <div class="bg-cream rounded-md p-5 mb-8">
            <h3 class="playfair-display text-xl mb-3">
                What's included?
            </h3>

            <ul class="text-sm leading-7 list-disc list-inside">
                <li>One character portrait</li>
                <li>Custom background colour</li>
                <li>High-resolution digital file</li>
                <li>Minor revisions</li>
            </ul>
            </div>

            
            <h3 class="playfair-display text-2xl mb-2">
            Pricing options
            </h3>

            <p class="text-sm text-[#75513D] mb-5">
            The final price depends on the level of detail and rendering.
            </p>

            <div class="flex flex-col gap-3 mb-8">

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Sketch</h4>
                <p class="text-sm text-[#75513D]">
                A loose sketch with minimal details ➜ €5
                </p>
            </div>

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Base Color</h4>
                <p class="text-sm text-[#75513D]">
                Clean lineart with flat colours and simple shading ➜ €7
                </p>
            </div>

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Full Render</h4>
                <p class="text-sm text-[#75513D]">
                Fully rendered artwork with detailed lighting, shading and finishing touches ➜ €10
                </p>
            </div>

            </div>

            <div class="bg-cream rounded-md p-5">
            <h3 class="playfair-display text-xl mb-2">
                Additional characters
            </h3>

            <p class="text-sm leading-7 text-[#75513D]">
                Each additional character adds 50% to the base price.
            </p>
            </div>

        </div>
        </div>
    </div>

    <div v-if="selectedService === 'half-body'">
    
        <div
        v-if="selectedService === 'half-body'"
        class="fixed inset-0 z-50 bg-brown/80 backdrop-blur-sm flex items-center justify-center p-4"
        @click="selectedService = null"
        >
        <div
            class="relative bg-cream text-brown w-full max-w-2xl max-h-[85vh] overflow-y-auto rounded-lg shadow-2xl p-8 md:p-10"
            @click.stop
        >
            
            <Button
            @click="selectedService = null"
            class="absolute top-4 right-5 text-2xl hover:opacity-60 transition"
            >
            <X :size="22" />
            </Button>

            <h2 class="playfair-display text-3xl mb-4">
            Half Body
            </h2>

            <p class="text-sm leading-7 text-[#75513D] mb-8">
            A detailed illustration of your favourite character or original character. The illustration is from the waist up.
            </p>

            
            <div class="bg-cream rounded-md p-5 mb-8">
            <h3 class="playfair-display text-xl mb-3">
                What's included?
            </h3>

            <ul class="text-sm leading-7 list-disc list-inside">
                <li>One character half-body illustration</li>
                <li>Custom background colour</li>
                <li>High-resolution digital file</li>
                <li>Minor revisions</li>
            </ul>
            </div>

            
            <h3 class="playfair-display text-2xl mb-2">
            Pricing options
            </h3>

            <p class="text-sm text-[#75513D] mb-5">
            The final price depends on the level of detail and rendering.
            </p>

            <div class="flex flex-col gap-3 mb-8">

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Sketch</h4>
                <p class="text-sm text-[#75513D]">
                A loose sketch with minimal details ➜ €7
                </p>
            </div>

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Base Color</h4>
                <p class="text-sm text-[#75513D]">
                Clean lineart with flat colours and simple shading ➜ €10
                </p>
            </div>

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Full Render</h4>
                <p class="text-sm text-[#75513D]">
                Fully rendered artwork with detailed lighting, shading and finishing touches ➜ €15
                </p>
            </div>

            </div>

            <div class="bg-cream rounded-md p-5">
            <h3 class="playfair-display text-xl mb-2">
                Additional characters
            </h3>

            <p class="text-sm leading-7 text-[#75513D]">
                Each additional character adds 50% to the base price.
            </p>
            </div>

        </div>
        </div>
    </div>

    <div v-if="selectedService === 'full-body'">
    
        <div
        v-if="selectedService === 'full-body'"
        class="fixed inset-0 z-50 bg-brown/80 backdrop-blur-sm flex items-center justify-center p-4"
        @click="selectedService = null"
        >
        <div
            class="relative bg-cream text-brown w-full max-w-2xl max-h-[85vh] overflow-y-auto rounded-lg shadow-2xl p-8 md:p-10"
            @click.stop
        >
            
            <Button
            @click="selectedService = null"
            class="absolute top-4 right-5 text-2xl hover:opacity-60 transition"
            >
            <X :size="22" />
            </Button>

            <h2 class="playfair-display text-3xl mb-4">
            Full Body
            </h2>

            <p class="text-sm leading-7 text-[#75513D] mb-8">
            A detailed illustration of your favourite character or original character. The illustration is a full-body depiction, from head to toe.
            </p>

            
            <div class="bg-cream rounded-md p-5 mb-8">
            <h3 class="playfair-display text-xl mb-3">
                What's included?
            </h3>

            <ul class="text-sm leading-7 list-disc list-inside">
                <li>One character half-body illustration</li>
                <li>Custom background colour</li>
                <li>High-resolution digital file</li>
                <li>Minor revisions</li>
            </ul>
            </div>

            
            <h3 class="playfair-display text-2xl mb-2">
            Pricing options
            </h3>

            <p class="text-sm text-[#75513D] mb-5">
            The final price depends on the level of detail and rendering.
            </p>

            <div class="flex flex-col gap-3 mb-8">

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Sketch</h4>
                <p class="text-sm text-[#75513D]">
                A loose sketch with minimal details ➜ €10
                </p>
            </div>

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Base Color</h4>
                <p class="text-sm text-[#75513D]">
                Clean lineart with flat colours and simple shading ➜ €15
                </p>
            </div>

            <div class="border border-[#B9A58E] rounded-md p-4">
                <h4 class="font-semibold mb-1">Full Render</h4>
                <p class="text-sm text-[#75513D]">
                Fully rendered artwork with detailed lighting, shading and finishing touches ➜ €20
                </p>
            </div>

            </div>

            <div class="bg-cream rounded-md p-5">
            <h3 class="playfair-display text-xl mb-2">
                Additional characters
            </h3>

            <p class="text-sm leading-7 text-[#75513D]">
                Each additional character adds 50% to the base price.
            </p>
            </div>

        </div>
        </div>
    </div>

    <section class="mb-20">

    <div class="text-center mb-10">
        <h2 class="playfair-display text-3xl mb-3">
        Terms of Service
        </h2>
        <p class="text-sm text-[#75513D]">
        Please read these guidelines before commissioning artwork.
        </p>
    </div>

    <div class="bg-[#F5EBDD] rounded-lg shadow-md p-6 md:p-10 max-w-4xl mx-auto">


        <div class="mb-8">
        <h3 class="playfair-display text-xl mb-4">01. General Rules</h3>

        <div class="mb-5">
            <h4 class="text-sm font-semibold mb-2">I will draw:</h4>
            <ul class="list-disc list-inside text-sm leading-8 text-[#75513D]">
            <li>Original characters</li>
            <li>Fanart of existing characters</li>
            <li>Selfship / OC x canon character</li>
            <li>Suggestive content</li>
            <li>MLP / Ponies</li>
            </ul>
        </div>

        <div>
            <h4 class="text-sm font-semibold mb-2">I will not draw:</h4>
            <ul class="list-disc list-inside text-sm leading-8 text-[#75513D]">
            <li>Full NSFW unless discussed in advance</li>
            <li>Gore / Excessive violence</li>
            <li>Hate symbols / Offensive content</li>
            <li>Mechanical / Robotic designs</li>
            <li>Overly complex designs (e.g. mechas, intricate armor, etc.)</li>
            <li>Excessively detailed backgrounds</li>
            <li>Any content that goes against my personal values or beliefs</li>
            <li>Realism</li>
            </ul>
        </div>
        </div>

   
        <div class="mb-8">
        <h3 class="playfair-display text-xl mb-3">02. Payment</h3>
        <p class="text-sm leading-7 text-[#75513D]">
            The payment for any commission must be made after I send the first sketch and before I start the final rendering unless it's a sketch, in that case the payment must be made before I start working on it. I accept payments through PayPal or other agreed-upon methods. Please note that I will not begin working on the final piece until the payment has been received.
        </p>
        </div>

    
        <div class="mb-8">
        <h3 class="playfair-display text-xl mb-3">03. Revisions</h3>
        <p class="text-sm leading-7 text-[#75513D]">
            I will provide a limited number of revisions during the sketch phase. Once the final rendering has begun, only minor adjustments will be accepted. Major changes or additional revisions may incur extra charges. Please communicate your feedback clearly and promptly during the sketch process to ensure a smooth revision process.
        </p>
        </div>

        <div class="mb-8">
        <h3 class="playfair-display text-xl mb-3">04. Delivery</h3>
        <p class="text-sm leading-7 text-[#75513D]">
            Once the final artwork is completed and approved, I will deliver the high-resolution digital file to you via email or a file-sharing service. Please ensure that your contact information is accurate and up-to-date to avoid any delivery issues. If you do not receive the file within a reasonable timeframe, please contact me to resolve the issue.
        </p>
        </div>

        <div class="mb-8">
        <h3 class="playfair-display text-xl mb-3">05. Usage Rights</h3>
        <p class="text-sm leading-7 text-[#75513D]">
            My artwork is for personal use only. You may not use it for commercial purposes, resell it, or claim it as your own. If you wish to use the artwork for commercial purposes, please contact me to discuss licensing options. You may share the artwork on social media or other platforms, but please credit me as the artist and provide a link to my portfolio or social media accounts.
        </p>
        </div>

        <div>
        <h3 class="playfair-display text-xl mb-3">06. Refunds & Cancellations</h3>
        <p class="text-sm leading-7 text-[#75513D]">
            I will only provide refunds in cases where I am unable to complete the commission due to unforeseen circumstances or if you are not satisfied with the sketch. If you wish to cancel a commission, please notify me before the process begins. Please understand that once the final artwork has been delivered, no refunds will be issued.
        </p>
        </div>

    </div>
    </section>


    </main>

  </div>
</template>

<style scoped>

</style>