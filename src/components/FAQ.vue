<template>
  <h2>
    <button
      type="button"
      :aria-expanded="isShow"
      :aria-controls="`faq-answer-${faqId}`"
      @click="onToggle"
    >
      <span class="text-preset-2">
        {{ data.question }}
      </span>
      <img :src="isShow ? IconMinus : IconPlus" alt="" />
    </button>
  </h2>
  <Transition name="fade">
    <div v-show="isShow" :id="`faq-answer-${faqId}`" class="faq-answer">
      <div class="faq-answer--inner text-preset-3">{{ data.answer }}</div>
    </div>
  </Transition>
</template>
<script setup>
import { computed } from "vue";
import IconPlus from "@/assets/images/icon-plus.svg";
import IconMinus from "@/assets/images/icon-minus.svg";
const props = defineProps({
  data: {
    type: Object,
    default: () => ({}),
  },
  idActive: {
    type: Number,
    default: -1,
  },
});

const emit = defineEmits(["toggle"]);

const faqId = computed(() => {
  return props.data.id;
});
const isShow = computed(() => {
  return props.idActive === faqId.value;
});

const onToggle = () => {
  emit("toggle", faqId.value);
};
</script>
<style lang="css" scoped>
button {
  border: none;
  background-color: transparent;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: var(--spacing-300) 0;
  text-align: left;
  font: inherit;

  span {
    color: var(--cl-purple-950);
  }
}
button:hover span,
button:focus-visible span {
  color: var(--cl-violet-600);
}
.faq-answer {
  color: var(--cl-purple-600);
  display: grid;
  grid-template-rows: 1fr;
  .faq-answer--inner {
    min-height: 0;
    overflow: hidden;
  }
}
.fade-enter-active,
.fade-leave-active {
  transition: grid-template-rows 0.3s ease;
}
.fade-enter-from,
.fade-leave-to {
  grid-template-rows: 0fr;
}
.fade-enter-to,
.fade-leave-from {
  grid-template-rows: 1fr;
}
@media screen and (max-width: 767px) {
  .text-preset-2 {
    font-size: 16px;
    line-height: 1;
  }
  .text-preset-3 {
    font-size: 14px;
    line-height: 1.5;
  }
}
</style>
