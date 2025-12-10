<template>
  <li class="flex justify-between gap-x-6 py-2">
    <div class="flex min-w-0 gap-x-4">
      <div class="flex flex-col">
        <svg
          viewBox="0 0 24 24"
          fill="currentColor"
          aria-hidden="true"
          class="size-12 text-gray-500"
        >
          <path
            d="M18.685 19.097A9.723 9.723 0 0 0 21.75 12c0-5.385-4.365-9.75-9.75-9.75S2.25 6.615 2.25 12a9.723 9.723 0 0 0 3.065 7.097A9.716 9.716 0 0 0 12 21.75a9.716 9.716 0 0 0 6.685-2.653Zm-12.54-1.285A7.486 7.486 0 0 1 12 15a7.486 7.486 0 0 1 5.855 2.812A8.224 8.224 0 0 1 12 20.25a8.224 8.224 0 0 1-5.855-2.438ZM15.75 9a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0Z"
            clip-rule="evenodd"
            fill-rule="evenodd"
          />
        </svg>
        <p class="text-sm/6 font-semibold text-center">{{ comment.author }}</p>
      </div>
      <div class="flex flex-col justify-center">
        <p class="truncate text-xs/5">{{ comment.content }}</p>
        <p class="text-xs/5 text-gray-400 text-start">
          {{ formattedDate }}
        </p>
      </div>
    </div>
    <UseReactions
      :reactions="comment.reactions"
      :user-reaction="comment.user_reaction"
      @updateUserReaction="handleUserReaction"
    />
  </li>
</template>
<script setup>
import UseReactions from "./UseReactions.vue";
import { useHelpers } from "@/composables/useHelpers";
import { computed } from "vue";

const props = defineProps({
  comment: {
    type: Object,
    required: true,
  },
});

const emit = defineEmits(["updateUserReaction"]);

const { formatDate } = useHelpers();
const formattedDate = computed(() => formatDate(props.comment.created_at));

const handleUserReaction = (newReaction) => {
  emit("updateUserReaction", props.comment.id, newReaction);
};
</script>
