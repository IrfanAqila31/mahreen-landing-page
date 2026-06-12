<script setup>
import { ref } from "vue";

const isMobileMenuOpen = ref(false);
</script>

<template>
  <header class="fixed top-4 left-0 w-full z-50 flex justify-center px-4">
    <nav
      aria-label="Navigasi Utama"
      class="bg-white/80 backdrop-blur-md border border-white/50 shadow-lg rounded-full w-full max-w-5xl px-6 py-3 flex items-center justify-between"
    >
      <a
        href="#"
        class="text-lg md:text-xl font-bold text-slate-900"
        aria-label="Logo Mahreen"
        >Mahreen <span class="text-red-600">Indonesia</span></a
      >
      <div class="hidden md:flex items-center space-x-8">
        <a
          href="#hero"
          class="text-sm font-bold text-slate-600 hover:text-red-600 transition-colors"
          >Beranda</a
        >
        <a
          href="#tentang"
          class="text-sm font-bold text-slate-600 hover:text-red-600 transition-colors"
          >Tentang Program</a
        >
        <a
          href="#cta"
          class="bg-red-600 text-white hover:bg-red-700 px-6 py-2.5 rounded-full font-bold text-sm shadow-md hover:shadow-red-500/30 transition-all duration-300 hover:-translate-y-0.5 inline-block"
        >
          Mulai Bergerak
        </a>
      </div>

      <button
        @click="isMobileMenuOpen = !isMobileMenuOpen"
        class="md:hidden text-slate-700 hover:text-red-600 transition duration-500 focus:outline-none p-1"
        aria-label="Buka Menu Utama"
      >
        <svg
          v-if="!isMobileMenuOpen"
          xmlns="http://www.w3.org/2000/svg"
          class="h-7 w-7"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M4 6h16M4 12h16M4 18h16"
          />
        </svg>

        <svg
          v-else
          xmlns="http://www.w3.org/2000/svg"
          class="h-7 w-7"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M6 18L18 6M6 6l12 12"
          />
        </svg>
      </button>
    </nav>
    <div
      v-show="isMobileMenuOpen"
      class="absolute top-20 left-4 right-4 bg-white/95 backdrop-blur-md rounded-2xl shadow-xl border border-slate-100 p-5 md:hidden flex flex-col space-y-2"
    >
      <a
        @click="isMobileMenuOpen = false"
        href="#hero"
        class="text-base font-bold text-slate-700 hover:text-red-600 p-3 rounded-lg hover:bg-slate-50 transition-colors"
      >
        Beranda
      </a>
      <a
        @click="isMobileMenuOpen = false"
        href="#tentang"
        class="text-base font-bold text-slate-700 hover:text-red-600 p-3 rounded-lg hover:bg-slate-50 transition-colors"
      >
        Tentang Program
      </a>
      <a
        @click="isMobileMenuOpen = false"
        href="#cta"
        class="self-start bg-red-600 text-white hover:bg-red-700 px-6 py-2.5 rounded-full font-bold text-sm shadow-md hover:shadow-red-500/30 transition-all duration-300 hover:-translate-y-0.5 inline-block"
      >
        Mulai Bergerak
      </a>
    </div>
  </header>
</template>
