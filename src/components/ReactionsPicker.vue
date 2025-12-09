<template>
  <div class="flex flex-row gap-3">
    <div v-for="reaction in availableReactions" :key="reaction.id">
      <div
        role="button"
        @click="onReaction(reaction)"
        @keydown.enter="onReaction(reaction)"
        class="border border-gray-300 rounded-md text-md hover:cursor-pointer hover:bg-gray-300 focus:outline-gray-300"
        tabindex="0"
      >
        {{ reaction.icon }}
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      availableReactions: [
        { id: 1, icon: "❤️" },
        { id: 2, icon: "😂" },
        { id: 3, icon: "👍" },
        { id: 4, icon: "😮" },
        { id: 5, icon: "👎" },
      ],
    };
  },
  methods: {
    onReaction(reaction) {
      this.$emit("select-reaction", reaction);
    },
  },
};
</script>
