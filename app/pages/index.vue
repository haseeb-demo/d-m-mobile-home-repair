<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: b } = await useFetch('/api/info.json', { default: () => null })

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

useSeoMeta({
  title: `${b.value?.title || 'Business'} | ${b.value?.category || 'Service'} in ${b.value?.complete_address?.city || 'Clovis'}`,
  description: `Professional mobile home repair and roofing services in ${b.value?.complete_address?.city || 'Clovis'}, CA. Contact us at ${b.value?.phone || ''} for inquiries.`,
  ogTitle: `${b.value?.title || 'Business'} | Roofing Contractor`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Mobile Menu State
const isMobileMenuOpen = ref(false)

// Contact Form State
const form = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

const submitForm = () => {
  if (form.website) return // Honeypot
  if (!form.name || !form.email || !form.message) return
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via the website`)
  const body = encodeURIComponent(`Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone}\n\nMessage:\n${form.message}`)
  
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

function cleanString(val: any) { return typeof val === 'string' ? val.trim() : '' }
</script>

<template>
  <div class="min-h-screen bg-white text-gray-900" style="--brand: #c2410c; --brand-dark: #9a3412; --brand-soft: #fff7ed; --brand-ink: #7c2d12;">
    <!-- Header -->
    <header class="sticky top-0 z-50 border-b border-gray-100 bg-white/95 backdrop-blur-xs">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#" class="text-xl font-bold tracking-tight text-gray-900">{{ b?.title }}</a>
        
        <div class="hidden md:flex gap-6 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>
        
        <UButton :to="`tel:${b?.phone}`" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <!-- Hero -->
    <section class="mx-auto max-w-7xl px-4 py-20 text-center">
      <h1 class="text-5xl font-extrabold tracking-tighter text-gray-900 md:text-6xl">{{ b?.title }}</h1>
      <p class="mt-6 text-xl text-gray-600 max-w-2xl mx-auto">Expert mobile home repair and professional roofing services in {{ b?.complete_address?.city || 'the local area' }}.</p>
      <div class="mt-10 flex gap-4 justify-center">
        <UButton href="#contact" size="xl" class="bg-(--brand) hover:bg-(--brand-dark)">Send an Enquiry</UButton>
      </div>
    </section>

    <!-- About -->
    <section id="about" class="bg-(--brand-soft) py-20">
      <div class="mx-auto max-w-4xl px-4">
        <h2 class="text-3xl font-bold mb-6">About Us</h2>
        <p class="text-lg text-gray-700 leading-relaxed">
          {{ b?.title }} provides dedicated roofing and mobile home repair services. We are committed to serving the residents of {{ b?.complete_address?.city || 'our community' }} with reliable workmanship. Whether you need repairs to your roof or general maintenance for your mobile home, we are here to help.
        </p>
      </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 mx-auto max-w-7xl px-4">
      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-8">Contact Us</h2>
          <div class="space-y-4">
            <p><strong>Phone:</strong> {{ b?.phone }}</p>
            <p><strong>Address:</strong> {{ b?.complete_address?.street }}, {{ b?.complete_address?.city }}, {{ b?.complete_address?.state }}</p>
          </div>
        </div>

        <form @submit.prevent="submitForm" class="bg-gray-50 p-8 rounded-2xl border border-gray-100">
          <div class="space-y-4">
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full p-2 border rounded-md" rows="4"></textarea>
            </div>
            
            <input v-model="form.website" type="text" class="hidden" tabindex="-1" aria-hidden="true" />

            <button type="submit" class="w-full bg-(--brand) text-white p-3 rounded-md font-semibold hover:bg-(--brand-dark)">Submit Enquiry</button>
            <p class="text-xs text-gray-500 mt-4">This form opens your email app with your message ready to send.</p>
          </div>

          <div v-if="formStatus === 'success'" class="mt-4 p-4 bg-green-50 text-green-800 rounded-md" role="alert">
            Your email app should have opened. If it did not, contact us directly at {{ b?.emails?.[0] || b?.phone }}.
          </div>
        </form>
      </div>
    </section>

    <!-- Footer -->
    <footer class="border-t py-12 text-center text-sm text-gray-500">
      <p>&copy; {{ new Date().getFullYear() }} {{ b?.title }}. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
/* Responsive tweaks if needed */
</style>
