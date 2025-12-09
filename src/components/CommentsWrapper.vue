<template>
  <div class="flex flex-col gap-3 w-full p-3">
    <div class="flex flex-row gap-3 items-center">
      <div>
        <basic-select
          v-model="selectedFilter"
          :options="filteringOptionsArray"
          placeholder="Sortuj po..."
        />
      </div>
    </div>

    <comment-card
      v-for="comment in sortedComments"
      :key="comment.id"
      v-bind="comment"
      @select-reaction="onSelectedReaction(comment.id, $event)"
    />
  </div>
</template>

<script setup>
import { computed, ref } from "vue";
import CommentCard from "./CommentCard.vue";
import BasicSelect from "./BasicSelect.vue";

const FILTERING_OPTIONS = {
  DEFAULT: "DEFAULT",
  MOST_RECENT: "most_recent",
  MOST_REACTIONS: "most_reactions",
};

const props = defineProps({
  comments: {
    type: Array,
    required: true,
  },
});

const selectedFilter = ref(FILTERING_OPTIONS.DEFAULT);

const filteringOptionsArray = [
  { value: FILTERING_OPTIONS.DEFAULT, label: "Domyślne" },
  { value: FILTERING_OPTIONS.MOST_RECENT, label: "Najnowsze" },
  { value: FILTERING_OPTIONS.MOST_REACTIONS, label: "Najwięcej reakcji" },
];

const sortedComments = computed(() => {
  const copy = [...props.comments];

  if (selectedFilter.value === FILTERING_OPTIONS.MOST_REACTIONS) {
    return sortByMostReactions(copy);
  }

  if (selectedFilter.value === FILTERING_OPTIONS.MOST_RECENT) {
    return sortByMostRecent(copy);
  }

  return copy;
});

function sortByMostReactions(array) {
  return array.sort((a, b) => {
    const aCount = Object.values(a.reactions || {}).reduce(
      (sum, val) => sum + val,
      0
    );
    const bCount = Object.values(b.reactions || {}).reduce(
      (sum, val) => sum + val,
      0
    );
    return bCount - aCount;
  });
}

function sortByMostRecent(array) {
  return array.sort((a, b) => new Date(b.created_at) - new Date(a.created_at));
}

function onSelectedReaction(commentId, event) {
  const selectedComment = props.comments.find(
    (comment) => comment.id === commentId
  );
  if (!selectedComment.user_reaction) {
    selectedComment.user_reaction = { icon: "" };
  }
  const reactionIcon = event.icon;

  const previousIcon = selectedComment.user_reaction.icon;

  if (previousIcon === reactionIcon) {
    if (selectedComment.reactions[reactionIcon] > 0) {
      selectedComment.reactions[reactionIcon]--;
    }
    selectedComment.user_reaction.icon = "";
    return;
  }
  if (previousIcon && selectedComment.reactions[previousIcon] > 0) {
    selectedComment.reactions[previousIcon]--;
  }

  selectedComment.user_reaction.icon = reactionIcon;
  selectedComment.reactions[reactionIcon]++;
}
</script>
