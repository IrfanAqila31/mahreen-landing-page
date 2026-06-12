<script setup></script>

<template>
  <footer class="bg-slate-900 text-slate-300 py-10 px-4 md:px-12">
    <div
      class="max-w-5xl mx-auto flex flex-col md:flex-row justify-between items-start md:items-center gap-6"
    >
      <div class="text-start">
        <a
          href="#"
          class="text-2xl font-bold text-white tracking-tight inline-block mb-1"
        >
          Mahreen <span class="text-red-500">Indonesia</span>
        </a>
        <p class="text-sm text-slate-400">
          &copy; {{ new Date().getFullYear() }} Mahreen. Berkarya untuk
          Indonesia.
        </p>
        <p class="text-xs text-slate-500 mt-1">
          Didesain & Dibangun oleh
          <a
            href="https://github.com/IrfanAqila31"
            target="_blank"
            class="text-slate-300 hover:text-white transition-colors"
            >Irfan Aqila Utama</a
          >
        </p>
      </div>

      <div
        class="flex flex-col md:flex-row justify-start md:justify-end gap-x-6 gap-y-3 text-sm font-medium"
      >
        <a href="#hero" class="hover:text-white transition-colors">Beranda</a>
        <a href="#tentang" class="hover:text-white transition-colors"
          >Tentang Program</a
        >
        <a href="#cta" class="hover:text-white transition-colors"
          >Mulai Bergerak</a
        >
      </div>
    </div>
  </footer>
</template>
