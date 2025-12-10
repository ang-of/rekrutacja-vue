<template>
  <div class="flex items-center gap-2">
    <div v-for="(count, reaction) in reactions" :key="reaction">
      <button
        class="relative inline-flex size-12 items-center justify-center rounded-md transition-colors"
        :class="userReaction === reaction ? 'bg-blue-500' : 'bg-neutral-950'"
        @click="handleSelectReaction(reaction)"
      >
        <div>
          {{ reaction }}
          {{ count }}
        </div>
      </button>
    </div>
  </div>
</template>
<script setup>
import { AVAILABLE_REACTIONS } from "@/constants/reactions";

const props = defineProps({
  reactions: {
    type: Object,
    required: true,
  },
  userReaction: {
    type: String,
    required: false,
    validator: (value) => {
      return value === null || AVAILABLE_REACTIONS.includes(value);
    },
  },
});

const emit = defineEmits(["updateUserReaction"]);

const handleSelectReaction = (reaction) => {
  emit("updateUserReaction", reaction);
};
</script>
