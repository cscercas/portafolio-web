<script setup lang="ts">
import { House, Mail, X } from '@lucide/vue';
import { Icon } from '@iconify/vue';

import { ref } from 'vue'

import { useForm } from 'vee-validate'

import {
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from '@/components/ui/form'

import { Input } from '@/components/ui/input'
import { Textarea } from '@/components/ui/textarea'
import { Button } from '@/components/ui/button'

const { handleSubmit } = useForm()

const onSubmit = handleSubmit((values) => {
  const subject = encodeURIComponent('Portfolio Contact')

  const body = encodeURIComponent(
    `Name: ${values.name}\n` +
    `Email: ${values.email}\n\n` +
    `Message:\n${values.message}`
  )

  window.location.href = `mailto:caospiece@gmail.com?subject=${subject}&body=${body}`
})

const showDiscord = ref(false)

</script>

<template>
  <div class="min-h-screen bg-cream text-brown">

    <header class="flex justify-between items-center px-6 md:px-8 py-5 border-b border-[#75513D]/30">
      <RouterLink to="/" class="flex items-center gap-2 hover:opacity-70 transition">
        <House :size="22" />
        <span class="text-sm">Home</span>
      </RouterLink>

      <span class="text-sm tracking-widest">
      CONTACT ⌯⌲
      </span>

    </header>


    <main class="px-4 md:px-8 py-10 md:py-16">

      <section class="w-full max-w-6xl min-h-162.5 mx-auto
        grid grid-cols-1 md:grid-cols-2
        bg-[#F5EBDD] rounded-lg shadow-xl overflow-hidden">

        <div class="p-8 md:p-12 lg:p-16
        flex flex-col justify-center
        border-b md:border-b-0 md:border-r
        border-[#B9A58E]">

           <h1 class="playfair-display text-4xl md:text-5xl mb-6">
            Get in touch
            </h1>

            <p class="text-sm leading-8 text-[#75513D] mb-10">
            Have a question, a commission you'd like to discuss or just want to say hello?
            Feel free to reach out! I'd love to hear from you.
            </p>

            <h2 class="playfair-display text-2xl mb-5">
            Find me here ☺
            </h2>

            <div class="flex flex-col gap-5">

            <a href="https://www.instagram.com/bluecxffee?knvt=MXZ2ZHkyM3VmdjJtdg%3D%3D&utm_source=qr" 
            class="flex items-center gap-3 hover:opacity-60 transition">
                <Icon icon="mdi:instagram" width="22" />
                <span class="text-sm">Instagram</span>
            </a>

           <button
                type="button"
                @click="showDiscord = !showDiscord"
                class="flex items-center gap-3 bg-transparent! border-0! p-0! m-0 rounded-none shadow-none text-brown text-left text-sm font-normal hover:bg-transparent hover:opacity-60 transition cursor-pointer"
                >
                <Icon icon="ic:baseline-discord" width="22" />
                <span>Discord</span>
            </button>

            <div
                v-if="showDiscord"
                class="mt-4 ml-8 bg-brown rounded-lg shadow-md p-5"
                >
                <div class="flex justify-between items-center mb-3 text-cream">
                    <h3 class="playfair-display text-lg">Find me on Discord</h3>

                <Button
                type="button"
                @click="showDiscord = false"
                class="text-xl hover:opacity-60 bg-transparent rounded-full"
                >
                <X :size="20" />
                </Button>
            </div>

            <p class="text-sm text-cream">My username is <strong>caospiece</strong> ! Send me a friend request</p>
            </div>

            <a
            href="mailto:caospiece@gmail.com"
            class="flex items-center gap-3 hover:opacity-60 transition"
            >
            <Mail :width="22" />
            <span class="text-sm">Email</span>
            </a>

            </div>
        </div>

        <div class="p-8 md:p-12 lg:p-16
        flex flex-col justify-center">

           <h2 class="playfair-display text-3xl mb-4">
            Send a message
            </h2>

            <p class="text-sm text-[#75513D] leading-7 mb-8">
            Fill in the form below and I'll get back to you as soon as possible.
            </p>

            <!-- FORM GOES HERE -->

            <form @submit="onSubmit" class="flex flex-col gap-5">

            <!-- NAME -->
            <FormField v-slot="{ componentField }" name="name">
                <FormItem>
                <FormLabel class="text-brown">Name</FormLabel>
                <FormControl>
                    <Input
                    placeholder="Your name"
                    v-bind="componentField"
                    class="bg-[#F5EBDD] border-[#B9A58E]"
                    />
                </FormControl>
                <FormMessage />
                </FormItem>
            </FormField>

            <!-- EMAIL -->
            <FormField v-slot="{ componentField }" name="email">
                <FormItem>
                <FormLabel class="text-brown">Email</FormLabel>
                <FormControl>
                    <Input
                    type="email"
                    placeholder="your@email.com"
                    v-bind="componentField"
                    class="bg-[#F5EBDD] border-[#B9A58E]"
                    />
                </FormControl>
                <FormMessage />
                </FormItem>
            </FormField>

            <!-- MESSAGE -->
            <FormField v-slot="{ componentField }" name="message">
                <FormItem>
                <FormLabel class="text-brown">Message</FormLabel>
                <FormControl>
                    <Textarea
                    placeholder="Write your message here..."
                    v-bind="componentField"
                    class="bg-[#F5EBDD] border-[#B9A58E] min-h-32 resize-y"
                    />
                </FormControl>
                <FormMessage />
                </FormItem>
            </FormField>

            <!-- SUBMIT -->
            <Button
                type="submit"
                class="bg-[#75513D] hover:bg-brown text-[#F5EBDD] w-full"
            >
                Send message
            </Button>

            </form>

        </div>

        </section>
    </main>
  </div>
</template>

<style scoped>

</style>