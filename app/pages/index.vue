<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { defineOgImage, useFetch, useHead, useSeoMeta } from '#imports'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => rawData.value)

// -- Metadata --
const title = computed(() => `${b.value?.title || 'Business'} | ${b.value?.category || 'Services'} in ${b.value?.complete_address?.city || 'Fresno'}`)
useSeoMeta({
  title: title.value,
  description: `Professional ${b.value?.category || 'general contracting services'} located in ${b.value?.complete_address?.city || 'Fresno'}, CA. Providing reliable construction and renovation solutions.`,
  ogTitle: title.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// -- Mandatory OG Images --
defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// -- Contact Form Logic --
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${form.value.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}

// -- Helpers --
const isOpen = ref(false)
const closeMenu = () => isOpen.value = false
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="container mx-auto px-4 h-20 flex items-center justify-between">
        <a href="#hero" class="text-xl font-bold tracking-tight">{{ b?.title }}</a>
        <div class="hidden md:flex gap-8 items-center">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <a href="#contact" class="px-5 py-2.5 rounded-full bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition">Get a Quote</a>
        </div>
        <button @click="isOpen = !isOpen" class="md:hidden p-2" aria-label="Menu" aria-expanded="false">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      <div v-if="isOpen" class="md:hidden border-b p-4 flex flex-col gap-4">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="closeMenu" class="font-medium p-2">{{ link.name }}</a>
      </div>
    </header>

    <main>
      <section id="hero" class="relative py-24 md:py-32 bg-slate-50">
        <div class="container mx-auto px-4 text-center">
          <h1 class="text-5xl md:text-7xl font-extrabold tracking-tighter mb-6 text-balance">{{ b?.title }}</h1>
          <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">{{ b?.category }} serving the {{ b?.complete_address?.city }} area.</p>
          <div class="flex flex-col sm:flex-row gap-4 justify-center">
            <a :href="`tel:${b?.phone}`" class="px-8 py-4 rounded-xl bg-(--brand) text-white font-bold text-lg hover:bg-(--brand-dark) transition">Call Now</a>
            <a href="#contact" class="px-8 py-4 rounded-xl bg-white text-slate-900 border border-slate-200 font-bold text-lg hover:bg-slate-100 transition">Request Quote</a>
          </div>
        </div>
      </section>

      <section id="about" class="py-24 container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-8">About Us</h2>
        <div class="grid md:grid-cols-2 gap-12 items-center">
          <div class="space-y-4 text-slate-600 leading-relaxed">
            <p>{{ b?.title }} provides professional construction services. We are dedicated to quality workmanship and client satisfaction in {{ b?.complete_address?.city }}.</p>
            <p>Our commitment to reliable general contracting ensures your projects are handled with care and precision.</p>
          </div>
          <div class="bg-(--brand-soft) p-8 rounded-2xl">
            <h3 class="font-bold text-(--brand-ink) mb-4">Service Details</h3>
            <ul class="space-y-3">
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Professional General Contracting</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Licensed and Insured</li>
              <li class="flex items-center gap-3"><UIcon name="i-lucide-check-circle" class="text-(--brand)" /> Accessible Parking Facilities</li>
            </ul>
          </div>
        </div>
      </section>

      <section id="services" class="py-24 bg-slate-50">
        <div class="container mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Expertise</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <div class="p-8 bg-white rounded-2xl border border-slate-100 shadow-sm">
              <UIcon name="i-lucide-hammer" class="size-10 text-(--brand) mb-4" />
              <h3 class="font-bold text-xl mb-2">Construction</h3>
              <p class="text-slate-600">Reliable general contracting solutions tailored to your project requirements.</p>
            </div>
            <div class="p-8 bg-white rounded-2xl border border-slate-100 shadow-sm">
              <UIcon name="i-lucide-building" class="size-10 text-(--brand) mb-4" />
              <h3 class="font-bold text-xl mb-2">Renovation</h3>
              <p class="text-slate-600">Expert upgrades and renovations for residential and commercial spaces.</p>
            </div>
            <div class="p-8 bg-white rounded-2xl border border-slate-100 shadow-sm">
              <UIcon name="i-lucide-file-text" class="size-10 text-(--brand) mb-4" />
              <h3 class="font-bold text-xl mb-2">Project Management</h3>
              <p class="text-slate-600">Coordination and oversight to keep your construction project on track.</p>
            </div>
          </div>
        </div>
      </section>

      <section id="contact" class="py-24 container mx-auto px-4">
        <h2 class="text-3xl font-bold mb-12">Contact Us</h2>
        <div class="grid lg:grid-cols-2 gap-16">
          <div class="space-y-8">
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-map-pin" class="size-6 text-(--brand) mt-1" />
              <div>
                <h4 class="font-bold">Address</h4>
                <p class="text-slate-600">{{ b?.address }}</p>
              </div>
            </div>
            <div class="flex items-start gap-4">
              <UIcon name="i-lucide-phone" class="size-6 text-(--brand) mt-1" />
              <div>
                <h4 class="font-bold">Phone</h4>
                <a :href="`tel:${b?.phone}`" class="text-(--brand) hover:underline">{{ b?.phone }}</a>
              </div>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-slate-50 p-8 rounded-2xl border border-slate-100 space-y-4">
            <input type="hidden" name="website" tabindex="-1" autocomplete="off" v-model="form.website" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required maxlength="100" class="w-full p-3 rounded-lg border border-slate-200" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required maxlength="254" class="w-full p-3 rounded-lg border border-slate-200" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required maxlength="2000" rows="4" class="w-full p-3 rounded-lg border border-slate-200"></textarea>
            </div>
            <button :disabled="status === 'sending'" class="w-full py-4 bg-(--brand) text-white font-bold rounded-lg hover:bg-(--brand-dark) transition">
              {{ status === 'sending' ? 'Opening email...' : 'Send Message' }}
            </button>
            <p class="text-xs text-slate-500 text-center">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="bg-slate-900 text-white py-12">
      <div class="container mx-auto px-4 text-center">
        <p class="font-bold text-lg mb-2">{{ b?.title }}</p>
        <p class="text-slate-400 text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>

    <div class="md:hidden fixed bottom-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)] z-40">
      <a :href="`tel:${b?.phone}`" class="flex-1 text-center py-3 bg-(--brand) text-white font-bold rounded-lg">Call</a>
      <a href="#contact" class="flex-1 text-center py-3 bg-slate-100 text-slate-900 font-bold rounded-lg">Quote</a>
    </div>
  </div>
</template>

<style>
  .size-6 { width: 1.5rem; height: 1.5rem; }
  .size-10 { width: 2.5rem; height: 2.5rem; }
</style>
