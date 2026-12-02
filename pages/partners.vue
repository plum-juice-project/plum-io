<template>
  <section class="title-header">
    <div class="title-header-content">
      <div class="title-heading">
        <h2 class="title-header-title">Partners</h2>
        <p class="title-paragraph blog-paragraph">
          We are grateful for the support of our sponsors, who help us maintain and grow our cluster. If you want to support us, please consider becoming a sponsor!
        </p>
      </div>
      <div class="blog-heading2">
        <div class="blog-content2">
          <NuxtImg src="/double-plum.png" alt="" />
        </div>
      </div>
    </div>
  </section>
  <section class="content-body partners-body">
    <Sponsors />
  </section>
</template>

<script setup>
import Sponsors from "~/components/Sponsors.vue";
</script>

<style>
.partners-body {
  margin-bottom: var(--space-sixunits);
}
</style>
