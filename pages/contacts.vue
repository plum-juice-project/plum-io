<template>
  <section class="title-header">
    <div class="title-header-content">
      <div class="title-heading">
        <h2 class="title-header-title">Contacts</h2>
        <p class="title-paragraph blog-paragraph">
          If you have any questions, please feel free to contact us.
        </p>
      </div>
      <div class="blog-heading2">
        <div class="blog-content2 contacts-header-img">
          <NuxtImg src="/straw-plum.png" alt="" />
        </div>
      </div>
    </div>
  </section>
  <div class="content-body contacts-content">
    <div class="contatcs-content-socials">
      <h1 class="contacts-content-socials-title">Our socials</h1>
      <div class="mt-6 text-4xl md:text-6xl lg:text-8xl w-full flex justify-center">
        <UsefulLinks :linkedin="true" />
      </div>
    </div>
    <Divider color="white" vspace="30" />
    <div class="contacts-content-header">
      <h1 class="contacts-content-form-title">Contact form</h1>
      <div class="contacts-content-form-content">
        <Form />
      </div>
    </div>
  </div>
</template>

<script>
import Form from "@/components/Form.vue";
export default {
  name: "contacts",
  components: {
    Form,
  },
};
</script>

<style>
/* the straw plum is square (the blog one is wide), so it is sized by height
   and centred on the yellow block */
.contacts-header-img img {
  display: block;
  width: auto;
  height: 12em;
  scale: 1;
  margin: 0 auto;
  bottom: 3.2em;
}

.contacts-content {
  color: #fff;
}

.contatcs-content-socials {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.contacts-content-socials-title {
  font-size: 3em;
  font-weight: 500;
  letter-spacing: 2px;
  margin: var(--space-oneandhalfunits);
}

.contacts-content-header {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}

.contacts-content-form-title {
  font-size: 3em;
  font-weight: 500;
  letter-spacing: 2px;
  margin: var(--space-twounits);
}

.contacts-content-form-content {
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
}


@media (max-width: 767px) {
  .contacts-content-socials-title,
  .contacts-content-form-title {
    font-size: 32px;
    letter-spacing: 0;
    text-align: center;
  }
}
</style>
