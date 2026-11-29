<template>
  <div class="before-after-view animate-fade-in">
    <BeforeAfterCreator />
  </div>
</template>

<script>
import BeforeAfterCreator from "../components/BeforeAfter/Main.vue";

export default {
  name: "BeforeAfterView",
  components: {
    BeforeAfterCreator,
  },
};
</script>
