<template>
  <select
    v-model="selectedOption"
    class="bg-gray-200 p-1.5 rounded-md hover:bg-gray-300 cursor-pointer focus:outline-none focus:ring-2 focus:ring-gray-300"
  >
    <option disabled value="" hidden>
      {{ placeholder }}
    </option>
    <option v-for="option in options" :key="option.value" :value="option.value">
      {{ option.label }}
    </option>
  </select>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  modelValue: {
    type: String,
    default: "",
  },
  options: {
    type: Array,
    required: true,
  },
  placeholder: {
    type: String,
    required: true,
  },
});

const emit = defineEmits(["update:modelValue"]);

const selectedOption = computed({
  get() {
    return props.modelValue;
  },
  set(val) {
    emit("update:modelValue", val);
  },
});
</script>
