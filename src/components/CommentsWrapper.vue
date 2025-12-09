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

<script>
import CommentCard from "./CommentCard.vue";
import BasicSelect from "./BasicSelect.vue";

const FILTERING_OPTIONS = {
  DEFAULT: "DEFAULT",
  MOST_RECENT: "most_recent",
  MOST_REACTIONS: "most_reactions",
};

export default {
  components: {
    CommentCard,
    BasicSelect,
  },
  props: {
    comments: {
      type: Array,
      required: true,
    },
  },
  data() {
    return {
      selectedFilter: FILTERING_OPTIONS.DEFAULT,
      filteringOptionsArray: [
        { value: FILTERING_OPTIONS.DEFAULT, label: "Domyślne" },
        { value: FILTERING_OPTIONS.MOST_RECENT, label: "Najnowsze" },
        { value: FILTERING_OPTIONS.MOST_REACTIONS, label: "Najwięcej reakcji" },
      ],
    };
  },
  computed: {
    sortedComments() {
      const commentsCopy = [...this.comments];

      if (this.selectedFilter === FILTERING_OPTIONS.MOST_REACTIONS) {
        return this.sortByMostReactions(commentsCopy);
      }

      if (this.selectedFilter === FILTERING_OPTIONS.MOST_RECENT) {
        return this.sortByMostRecent(commentsCopy);
      }

      return commentsCopy;
    },
  },
  methods: {
    sortByMostReactions(array) {
      return array.sort((a, b) => {
        const aReactionsCount = Object.values(a.reactions).reduce(
          (sum, count) => sum + count,
          0
        );
        const bReactionsCount = Object.values(b.reactions).reduce(
          (sum, count) => sum + count,
          0
        );
        return bReactionsCount - aReactionsCount;
      });
    },
    sortByMostRecent(array) {
      return array.sort(
        (a, b) => new Date(b.created_at) - new Date(a.created_at)
      );
    },
    onSelectedReaction(commentId, event) {
      const selectedComment = this.comments.find(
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
    },
  },
};
</script>
