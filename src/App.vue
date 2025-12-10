<template>
  <div
    class="min-h-screen pt-5 text-center gap-5 flex flex-col mx-auto max-w-4xl"
  >
    <div class="text-3xl font-semibold sm:text-5xl">
      {{ headerText }}
    </div>
    <CommentsListFilters
      @sortByReaction="handleSortReaction"
      @sortByDate="handleSortByDate"
    />
    <CommentsList
      ref="commentsList"
      :sort-by-reaction="sortByReaction"
      :date-sort="dateSort"
    />
  </div>
</template>
<script setup>
import { computed, ref, useTemplateRef } from "vue";
import CommentsList from "./components/CommentsList.vue";
import CommentsListFilters from "./components/CommentsListFilters.vue";

const commentsList = useTemplateRef("commentsList");
const totalComments = computed(() => {
  return commentsList.value?.numberOfComments ?? 0;
});
const headerText = computed(() => `Liczba komentarzy: ${totalComments.value}`);

const sortByReaction = ref(null);
const handleSortReaction = (reaction) => {
  sortByReaction.value = reaction;
};
const dateSort = ref(null);
const handleSortByDate = (isSortedByDate) => {
  dateSort.value = isSortedByDate;
};
</script>
