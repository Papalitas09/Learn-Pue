<template>
  <button 
    class="bg-black text-white border-4 border-black px-6 py-3 text-2xl font-bold shadow-[6px_6px_0px_rgba(0,0,0,1)] active:translate-x-[4px] active:translate-y-[4px] active:shadow-none transition"
    @click="$emit('increment')"
  >
    {{ label }}
  </button>
</template>

<script setup>
defineProps({
  label: {
    type: String,
    default: 'Click Me'
  }
})
</script>
