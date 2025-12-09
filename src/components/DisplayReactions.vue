<template>
  <div class="flex flex-row gap-3 overflow flex-wrap">
    <div v-for="reaction in sortedReactions" :key="reaction.icon">
      <div
        @click="onSelectReaction(reaction)"
        @keydown.enter="onSelectReaction(reaction)"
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

<script setup>
import { computed } from "vue";

const props = defineProps({
  reactions: {
    type: Array,
    required: true,
  },
  selected: {
    type: Object,
    default: null,
  },
});

const emit = defineEmits(["select-reaction"]);

const filteredReactions = computed(() =>
  props.reactions.filter((reaction) => reaction.count > 0)
);

const sortedReactions = computed(() =>
  [...filteredReactions.value].sort((a, b) => b.count - a.count)
);

function onSelectReaction(reaction) {
  emit("select-reaction", reaction);
}
</script>
