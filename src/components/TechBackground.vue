<template>
  <div class="pointer-events-none fixed inset-0 -z-10 overflow-hidden select-none" aria-hidden="true">
    <!-- Base arquitectónica (papel técnico en claro / azul marino blueprint en oscuro) -->
    <div class="absolute inset-0 bg-blueprint-paper"></div>

    <!-- Marca de agua geométrica del rombo Renault en esquina superior derecha -->
    <div class="absolute -top-24 -right-24 opacity-[0.045] dark:opacity-[0.08] text-[#1145B5] dark:text-[#3B82F6] transition-opacity duration-300">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 66 86" class="w-[420px] sm:w-[580px] lg:w-[700px] fill-current">
        <path d="m52.3 43-23 43H23L0 43 22.9 0h6.5L6.5 43l19.6 36.9L45.7 43 34.3 21.5l3.3-6.1L52.3 43zM42.5 0h-6.6L13.1 43l14.7 27.6 3.2-6.1L19.6 43 39.2 6l19.6 37-22.9 43h6.6l22.8-43L42.5 0z" />
      </svg>
    </div>

    <!-- Resplandor ambiental sutil en modo claro -->
    <div
      class="absolute inset-x-0 top-0 h-[36rem] dark:hidden"
      style="background: radial-gradient(ellipse 70% 55% at 15% 0%, rgba(17, 69, 181, 0.065), transparent 70%);"
    ></div>

    <!-- Resplandor ambiental azul cobalto + toque ámbar sutil en modo oscuro -->
    <div
      class="hidden dark:block absolute inset-x-0 top-0 h-[42rem]"
      style="background: radial-gradient(ellipse 68% 55% at 18% 0%, rgba(30, 90, 240, 0.22), transparent 72%), radial-gradient(ellipse 40% 35% at 88% 12%, rgba(242, 183, 5, 0.08), transparent 65%);"
    ></div>
  </div>
</template>
