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

<script setup>
import { ref, onMounted, onBeforeUnmount } from "vue";

const props = defineProps({
  text: {
    type: String,
    default: "",
  },
});

const show = ref(false);
const triggerRef = ref(null);

function onClickTrigger() {
  show.value = !show.value;
}

function handleOutsideClick(event) {
  const el = triggerRef.value;
  if (!el) return;

  if (!el.contains(event.target)) {
    show.value = false;
  }
}

onMounted(() => {
  document.addEventListener("click", handleOutsideClick);
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleOutsideClick);
});
</script>
