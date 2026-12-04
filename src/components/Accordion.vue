<template>
  <section class="container">
    <header class="header">
      <img src="../assets/images/icon-star.svg" alt="header-icon" />
      <h1 class="text-preset-1">FAQs</h1>
    </header>
    <ul>
      <li v-for="faq in faqs" :key="faq.id">
        <FAQ :data="faq"/>
      </li>
    </ul>
  </section>
</template>
<script setup>
import FAQ from './FAQ.vue';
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
</script>
<style>
.container {
  background-color: var(--cl-white);
  border-radius: 16px;
  box-shadow: 0px 32px 56px 0px #5000761a;
  min-width: 600px;
  padding: var(--spacing-400);
}
.header {
  display: flex;
  align-items: center;
  gap: 24px;
  padding-bottom: var(--spacing-300);
  svg {
    width: 40px;
    height: 40px;
  }
  h1 {
    color: var(--cl-purple-950);
  }
}
</style>
