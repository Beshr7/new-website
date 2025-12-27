<script setup>
import { Icon } from '@iconify/vue';

const features = [
  {
    title: 'Blazing Fast',
    description: 'Optimized for speed with modern tech stack and edge caching capabilities.',
    icon: 'heroicons:rocket-launch'
  },
  {
    title: 'Responsive Design',
    description: 'Looks perfect on every device, from mobile phones to 4k desktop screens.',
    icon: 'heroicons:device-phone-mobile'
  },
  {
    title: 'Easy Management',
    description: 'Update your content effortlessly with our integrated admin dashboard.',
    icon: 'heroicons:adjustments-horizontal'
  }
]
</script>

<template>
  <div class="min-h-screen bg-slate-900 text-white font-sans selection:bg-indigo-500 selection:text-white overflow-x-hidden">
    <!-- Navbar -->
    <header class="fixed top-0 left-0 right-0 z-50 border-b border-white/10 bg-slate-900/80 backdrop-blur-md transition-all duration-300">
      <div class="container mx-auto px-6 h-20 flex items-center justify-between">
        <a href="#" class="text-2xl font-bold tracking-tighter flex items-center gap-2">
          <div class="w-8 h-8 rounded-lg bg-gradient-to-br from-indigo-500 to-teal-400 flex items-center justify-center">
             <Icon icon="heroicons:bolt-20-solid" class="text-white w-5 h-5" />
          </div>
          <span class="font-outfit">AURA</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-300">
          <a href="#features" class="hover:text-white transition-colors">Features</a>
          <a href="#about" class="hover:text-white transition-colors">About</a>
          <a href="#pricing" class="hover:text-white transition-colors">Pricing</a>
        </nav>

        <div class="flex items-center gap-4">
          <RouterLink to="/admin" class="hidden md:flex items-center gap-2 text-sm font-medium text-slate-400 hover:text-white transition-colors">
            Log in
          </RouterLink>
          <a href="#contact" class="px-5 py-2.5 rounded-full bg-white text-slate-900 text-sm font-semibold hover:bg-slate-100 transition-colors">
            Get Started
          </a>
        </div>
      </div>
    </header>

    <!-- Hero Section -->
    <main>
      <section class="relative pt-32 pb-20 md:pt-48 md:pb-32 overflow-hidden">
        <!-- Background Elements -->
        <div class="absolute top-0 left-1/2 -translate-x-1/2 w-full h-full max-w-7xl pointer-events-none">
          <div class="absolute top-20 left-20 w-72 h-72 bg-indigo-500/20 rounded-full blur-[100px]"></div>
          <div class="absolute bottom-20 right-20 w-96 h-96 bg-teal-500/10 rounded-full blur-[100px]"></div>
        </div>

        <div class="container mx-auto px-6 relative z-10 text-center">
          <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full border border-indigo-500/30 bg-indigo-500/10 text-indigo-300 text-xs font-medium mb-8 animate-fade-in-up">
            <span class="relative flex h-2 w-2">
              <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-indigo-400 opacity-75"></span>
              <span class="relative inline-flex rounded-full h-2 w-2 bg-indigo-500"></span>
            </span>
            Is your website working for you?
          </div>

          <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight mb-6 font-outfit leading-tight">
            Next-Gen Creative. <br class="hidden md:block" />
            <span class="text-transparent bg-clip-text bg-gradient-to-r from-indigo-400 via-purple-400 to-teal-400">
              Accelerated.
            </span>
          </h1>

          <p class="text-lg md:text-xl text-slate-400 max-w-2xl mx-auto mb-10 leading-relaxed">
            Unleash your brand's potential with pixel-perfect design and engineering. 
            Aura provides the foundation you need to scale.
          </p>

          <div class="flex flex-col md:flex-row items-center justify-center gap-4">
            <button class="px-8 py-4 rounded-full bg-gradient-to-r from-indigo-600 to-indigo-500 hover:from-indigo-500 hover:to-indigo-400 text-white font-semibold text-lg shadow-lg shadow-indigo-500/25 transition-all hover:scale-105 active:scale-95">
              Start Building
            </button>
            <button class="px-8 py-4 rounded-full bg-slate-800 hover:bg-slate-700 text-white font-semibold text-lg border border-slate-700 transition-all hover:scale-105 active:scale-95 flex items-center gap-2 group">
              <Icon icon="heroicons:play-circle" class="w-6 h-6 text-slate-400 group-hover:text-white transition-colors" />
              View Demo
            </button>
          </div>

          <!-- Hero Image / Visual -->
          <div class="mt-20 relative mx-auto max-w-5xl">
            <div class="absolute -inset-1 bg-gradient-to-r from-indigo-500 to-teal-400 rounded-2xl blur opacity-20 group-hover:opacity-40 transition duration-1000 group-hover:duration-200"></div>
            <div class="relative rounded-2xl bg-slate-800/50 border border-white/10 backdrop-blur-xl p-2 md:p-4 shadow-2xl">
               <div class="aspect-video rounded-lg bg-slate-900/80 overflow-hidden relative group">
                  <div class="absolute inset-0 flex items-center justify-center">
                    <p class="text-slate-500 font-medium">Interactive Preview / Dashboard Image</p>
                  </div>
                  <!-- Decorative UI elements -->
                  <div class="absolute top-4 left-4 right-4 h-8 bg-slate-800 rounded flex items-center px-3 gap-2">
                    <div class="w-3 h-3 rounded-full bg-red-500/50"></div>
                    <div class="w-3 h-3 rounded-full bg-yellow-500/50"></div>
                    <div class="w-3 h-3 rounded-full bg-green-500/50"></div>
                  </div>
               </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Features Grid -->
      <section id="features" class="py-24 bg-slate-950/50">
        <div class="container mx-auto px-6">
           <div class="text-center mb-16">
              <h2 class="text-3xl md:text-4xl font-bold mb-4 font-outfit">Crafted for Excellence</h2>
              <p class="text-slate-400 max-w-xl mx-auto">Everything you need to launch a high-performance website that converts.</p>
           </div>

           <div class="grid md:grid-cols-3 gap-8">
              <div v-for="(feature, i) in features" :key="i" class="p-8 rounded-2xl bg-slate-900 border border-white/5 hover:border-indigo-500/30 transition-colors group">
                <div class="w-12 h-12 rounded-lg bg-indigo-500/10 flex items-center justify-center mb-6 group-hover:bg-indigo-500/20 transition-colors">
                  <Icon :icon="feature.icon" class="w-6 h-6 text-indigo-400" />
                </div>
                <h3 class="text-xl font-semibold mb-3">{{ feature.title }}</h3>
                <p class="text-slate-400 leading-relaxed">{{ feature.description }}</p>
              </div>
           </div>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t border-white/10 bg-slate-950 text-slate-400 text-sm">
      <div class="container mx-auto px-6 text-center">
        <p>&copy; {{ new Date().getFullYear() }} Aura. All rights reserved.</p>
      </div>
    </footer>
  </div>
</template>

<style scoped>
.font-outfit {
  font-family: 'Outfit', sans-serif;
}
</style>
