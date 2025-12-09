<template>
  <div
    class="relative inline-block"
    @keydown.enter.prevent="onClickTrigger"
    @keydown.space.prevent="onClickTrigger"
    @click="onClickTrigger"
  >
    <slot />
    <div
      v-show="show"
      class="absolute z-50 px-2 p-2 text-sm rounded-md shadow bottom-full left-1/2 -translate-x-1/2 mb-2 bg-gray-100 shadow-lg"
    >
      <slot name="content">
        {{ text }}
      </slot>
    </div>
  </div>
</template>

<script>
export default {
  name: "Tooltip",

  props: {
    text: {
      type: String,
      default: "",
    },
  },

  data() {
    return {
      show: false,
    };
  },

  methods: {
    onClickTrigger(event) {
      this.show = !this.show;
      event.stopPropagation();
    },
    handleOutsideClick(event) {
      if (!this.$el) {
        return;
      }
      if (!this.$el.contains(event.target)) {
        this.show = false;
      }
    },
  },
  mounted() {
    document.addEventListener("click", this.handleOutsideClick);
  },
  beforeDestroy() {
    document.removeEventListener("click", this.handleOutsideClick);
  },
};
</script>
