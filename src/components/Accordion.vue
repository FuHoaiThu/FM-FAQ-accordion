<template>
  <section class="container">
    <header class="header">
      <img src="../assets/images/icon-star.svg" alt="" />
      <h1 class="text-preset-1">FAQs</h1>
    </header>
    <ul>
      <li v-for="faq in faqs" :key="faq.id">
        <FAQ :data="faq" :idActive="faqActive" @toggle="handleUpdateActiveId" />
      </li>
    </ul>
  </section>
</template>
<script setup>
import { ref } from "vue";
import FAQ from "./FAQ.vue";
const faqs = [
  {
    id: 0,
    question: "What is Frontend Mentor, and how will it help me?",
    answer:
      "Frontend Mentor offers realistic coding challenges to help developers improve their frontend coding skills with projects in HTML, CSS, and JavaScript. It's suitable for all levels and ideal for portfolio building. ",
  },
  {
    id: 1,
    question: "Is Frontend Mentor free?",
    answer:
      "Yes, Frontend Mentor offers both free and premium coding challenges, with the free option providing access to a range of projects suitable for all skill levels.",
  },
  {
    id: 2,
    question: "Can I use Frontend Mentor projects in my portfolio?",
    answer:
      "Yes, you can use projects completed on Frontend Mentor in your portfolio. It's an excellent way to showcase your skills to potential employers!",
  },
  {
    id: 3,
    question: "How can I get help if I'm stuck on a Frontend Mentor challenge?",
    answer:
      "The best place to get help is inside Frontend Mentor's Discord community. There's a help channel where you can ask questions and seek support from other community members.",
  },
];
const faqActive = ref(-1);

const handleUpdateActiveId = (id) => {
  faqActive.value = faqActive.value === id ? -1 : id;
};
</script>
<style>
.container {
  background-color: var(--cl-white);
  border-radius: 16px;
  box-shadow: 0px 32px 56px 0px #5000761a;
  width: 600px;
  padding: var(--spacing-400);
}
.header {
  display: flex;
  align-items: center;
  gap: 24px;
  img {
    width: 40px;
    height: 40px;
  }
  h1 {
    color: var(--cl-purple-950);
  }
}
ul li {
  border-bottom: 1px solid var(--cl-purple-100);
}
@media screen and (max-width: 767px) {
  .container {
    margin: 0 15px;
    padding: var(--spacing-300);
  }
  .header {
    img {
      width: 24px;
      height: 24px;
    }
    h1 {
      font-size: 32px;
      line-height: 1;
    }
  }
}
</style>
