<template>
  <ul role="list" class="divide-y divide-white/5">
    <CommentSingleItem
      v-for="comment in sortedComments"
      :key="comment.id"
      :comment="comment"
      @updateUserReaction="handleUserReaction"
    />
  </ul>
</template>
<script setup>
import CommentSingleItem from "./CommentSingleItem.vue";
import commentsJson from "../../public/comments.json";
import { computed, ref } from "vue";
import { AVAILABLE_REACTIONS } from "@/constants/reactions";

const props = defineProps({
  sortByReaction: {
    type: String,
    default: null,
    validator: (value) => {
      return value === null || AVAILABLE_REACTIONS.includes(value);
    },
  },
  dateSort: {
    type: [Boolean, null],
    default: null,
  },
});

const comments = ref(commentsJson);

const numberOfComments = computed(() => comments.value.length);

const handleUserReaction = (commentId, reaction) => {
  const commentToEdit = comments.value.find(
    (comment) => comment.id === commentId
  );

  if (!commentToEdit) return;

  if (commentToEdit.user_reaction === reaction) {
    commentToEdit.user_reaction = null;
    commentToEdit.reactions[reaction]--;
  } else {
    commentToEdit.reactions[reaction]++;
    if (commentToEdit.user_reaction)
      commentToEdit.reactions[commentToEdit.user_reaction]--;
    commentToEdit.user_reaction = reaction;
  }
};

const sortedComments = computed(() => {
  if (props.sortByReaction === null && props.dateSort === null) {
    return comments.value;
  }

  let result = [...comments.value];

  result.sort((a, b) => {
    if (props.sortByReaction) {
      const countA = a.reactions[props.sortByReaction] ?? 0;
      const countB = b.reactions[props.sortByReaction] ?? 0;
      if (countA !== countB) {
        return countB - countA;
      }
    }

    if (props.dateSort !== null) {
      const dateA = new Date(a.created_at);
      const dateB = new Date(b.created_at);
      return props.dateSort ? dateA - dateB : dateB - dateA;
    }

    return 0;
  });

  return result;
});

defineExpose({
  numberOfComments,
});
</script>
