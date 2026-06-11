<script setup>
import techCompanySvg from "../assets/tech company-amico.svg";
</script>

<template>
  <section id="hero" class="pt-32 pb-24 px-4 md:px-8 overflow-hidden">
    <div
      class="max-w-7xl mx-auto flex flex-col-reverse md:flex-row items-center gap-12 lg:gap-20"
    >
      <div
        class="w-full md:w-1/2 flex flex-col items-center md:items-start md:text-left mt-8 md:mt-0"
      >
        <h1
          class="text-3xl md:text-4xl lg:text-6xl font-extrabold text-slate-900 mb-6 tracking-tight"
        >
          Nyalakan Semangat <br class="hidden xl:block" />Berkarya untuk
          <span class="text-red-600">Indonesia</span>
        </h1>

        <p
          class="text-lg md:text-xl text-slate-600 mb-10 leading-relaxed max-w-xl"
        >
          Saatnya berkolaborasi, kembangkan potensimu, dan ciptakan solusi
          teknologi yang membawa dampak nyata bagi masa depan bangsa.
        </p>

        <div
          class="flex flex-col sm:flex-row gap-4 w-full justify-center md:justify-start items-center"
        >
          <a
            href="#cta"
            class="bg-red-600 text-white hover:bg-red-700 px-6 py-3 lg:px-8 lg:py-3.5 rounded-full font-bold text-base md:text-sm lg:text-lg shadow-lg hover:shadow-red-500/30 transition-all duration-300 hover:-translate-y-1 w-full sm:w-auto text-center"
          >
            Mulai Bergerak
          </a>
          <a
            href="#tentang"
            class="bg-white text-slate-700 border-2 border-slate-200 hover:border-slate-300 hover:bg-slate-50 px-6 py-3 lg:px-8 lg:py-3.5 rounded-full font-bold text-base md:text-sm lg:text-lg shadow-sm transition-all duration-300 hover:-translate-y-1 w-full sm:w-auto text-center"
          >
            Tentang Program
          </a>
        </div>
      </div>

      <div class="w-full md:w-1/2 flex justify-center">
        <img
          :src="techCompanySvg"
          alt="Tech Company"
          class="w-full max-w-lg h-auto drop-shadow-2xl rounded-2xl"
        />
      </div>
    </div>
  </section>
</template>

<style scoped></style>
