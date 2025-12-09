<template>
  <div class="flex flex-row gap-3 overflow flex-wrap">
    <div v-for="reaction in sortedReactions" :key="reaction.icon">
      <div
        @click="onReaction(reaction)"
        @keydown.enter="onReaction(reaction)"
        :class="[
          'cursor-pointer bg-gray-100 px-2 py-1 border-2 border-gray-100 rounded hover:bg-gray-300 text-sm focus:outline-gray-200',
          {
            'border-gray-300': selected?.icon === reaction.icon,
          },
        ]"
        role="button"
        tabindex="0"
      >
        {{ reaction.icon }} {{ reaction.count }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    reactions: {
      type: Array,
      required: true,
    },
    selected: {
      type: Object,
      default: () => ({}),
    },
  },

  computed: {
    filteredReactions() {
      return this.reactions.filter((reaction) => reaction.count > 0);
    },
    sortedReactions() {
      return [...this.filteredReactions].sort((a, b) => b.count - a.count);
    },
  },
  methods: {
    onReaction(reaction) {
      this.$emit("select-reaction", reaction);
    },
  },
};
</script>
