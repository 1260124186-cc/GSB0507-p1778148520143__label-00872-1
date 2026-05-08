<template>
  <svg
    :width="size"
    :height="size"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
    stroke-linecap="round"
    stroke-linejoin="round"
  >
    <path v-if="name === 'user'" d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
    <circle v-if="name === 'user'" cx="12" cy="7" r="4"></circle>

    <rect v-if="name === 'lock'" x="3" y="11" width="18" height="11" rx="2" ry="2"></rect>
    <path v-if="name === 'lock'" d="M7 11V7a5 5 0 0 1 10 0v4"></path>

    <path v-if="name === 'eye'" d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"></path>
    <circle v-if="name === 'eye'" cx="12" cy="12" r="3"></circle>

    <path v-if="name === 'eye-off'" d="M17.94 17.94A10.07 10.07 0 0 1 12 20c-7 0-11-8-11-8a18.45 18.45 0 0 1 5.06-5.94M9.9 4.24A9.12 9.12 0 0 1 12 4c7 0 11 8 11 8a18.5 18.5 0 0 1-2.16 3.19m-6.72-1.07-2.3 2.3"></path>
    <line v-if="name === 'eye-off'" x1="1" y1="1" x2="23" y2="23"></line>

    <path v-if="name === 'search'" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
    <path v-if="name === 'menu'" d="M4 6h16M4 12h16M4 18h16"></path>
    <path v-if="name === 'x'" d="M18 6L6 18M6 6l12 12"></path>
    <path v-if="name === 'chevron-up'" d="M18 15l-6-6-6 6"></path>
    <path v-if="name === 'chevron-left'" d="M15 18l-6-6 6-6"></path>
    <path v-if="name === 'chevron-right'" d="M9 18l6-6-6-6"></path>
    <path v-if="name === 'upload'" d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4M17 8l-5-5-5 5M12 3v12"></path>
  </svg>
</template>

<script setup>
defineProps({
  name: String,
  size: {
    type: [Number, String],
    default: 24
  }
})
</script>
