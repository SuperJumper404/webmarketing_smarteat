<template>
  <footer class="border-t border-gray-100 bg-gray-950 text-white">
    <div class="mx-auto grid max-w-[86rem] px-4 py-8 sm:px-6 md:grid-cols-[minmax(0,1fr)_auto] md:gap-x-6 lg:px-8">
      <div>
        <p class="text-xl font-bold">
          Smart<span class="text-primary-300">Eat</span>
        </p>
        <p class="mt-2 text-sm text-gray-300">
          {{ content.text }}
        </p>
      </div>
      <p class="mt-1 text-xs text-gray-400 md:col-span-2">
        {{ content.legalNotice }}
      </p>
      <div class="mt-6 flex flex-col gap-2 text-sm text-gray-300 sm:flex-row sm:gap-6 md:col-start-2 md:row-start-1 md:mt-0 md:self-center">
        <a class="transition hover:text-white" :href="content.phoneHref">{{ content.phone }}</a>
        <a class="transition hover:text-white" :href="content.whatsappHref" target="_blank" rel="noreferrer">
          {{ content.whatsapp }}
        </a>
        <a class="transition hover:text-white" :href="content.emailHref">{{ content.email }}</a>
        <a class="transition hover:text-white" :href="content.instagramHref" target="_blank" rel="noreferrer">
          {{ content.instagram }}
        </a>
      </div>
    </div>
  </footer>
</template>

<script setup>
defineProps({
  content: {
    type: Object,
    required: true,
  },
});
</script>
