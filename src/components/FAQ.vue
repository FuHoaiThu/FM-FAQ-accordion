<template>
  <button>
    {{ data.question }}
  </button>
</template>
<script setup>
const props = defineProps({
  data: {
    type: Object,
    default: () => ({}),
  },
});
</script>
