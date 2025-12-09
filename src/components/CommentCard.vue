<template>
  <div
    class="flex flex-col p-5 bg-white rounded-2xl gap-4 shadow-sm hover:shadow-lg"
  >
    <div class="flex flex-row gap-2 items-center">
      <img
        :src="`https://picsum.photos/seed/${id}/200/300`"
        class="w-6 h-6 rounded-full"
      />
      <span class="text-gray-800 text-sm font-semibold">
        {{ author }}
      </span>
      <span class="text-gray-500 text-xs">
        {{ createdAtParsed }}
      </span>
    </div>

    <span class="text-gray-800 tracking-wide">
      {{ content }}
    </span>

    <div class="flex flex-row gap-3 items-center">
      <tooltip>
        <template #content>
          <reactions-picker
            @select-reaction="onSelectedReaction"
            :selected="user_reaction"
          />
        </template>
        <div
          class="bg-gray-100 p-1 w-8 h-8 rounded-md flex items-center justify-center cursor-pointer hover:bg-gray-200 focus:outline-gray-200"
          role="button"
          tabindex="0"
        >
          <icon-reactions class="w-6 h-6 text-gray-500" />
        </div>
      </tooltip>
      <display-reactions
        :reactions="mappedReactions"
        @select-reaction="onSelectedReaction"
        :selected="user_reaction"
      />
    </div>
  </div>
</template>

<script>
import ReactionsPicker from "./ReactionsPicker.vue";
import Tooltip from "./Tooltip.vue";
import IconReactions from "./icons/IconReactions.vue";
import DisplayReactions from "./DisplayReactions.vue";
import { useHelpers } from "../composables/useHelpers.js";

const { formatDate } = useHelpers();
export default {
  components: {
    ReactionsPicker,
    Tooltip,
    IconReactions,
    DisplayReactions,
  },
  props: {
    author: {
      type: String,
      required: true,
    },
    content: {
      type: String,
      required: true,
    },
    created_at: {
      type: String,
      required: true,
    },
    user_reaction: {
      type: Object,
      default: () => ({}),
    },
    reactions: {
      type: Object,
      required: true,
    },
    id: {
      type: Number,
      required: true,
    },
  },
  methods: {
    onSelectedReaction(reaction) {
      this.$emit("select-reaction", reaction);
    },
  },
  computed: {
    createdAtParsed() {
      return formatDate(this.created_at);
    },
    mappedReactions() {
      return Object.entries(this.reactions).map(([icon, count]) => ({
        icon,
        count,
      }));
    },
  },
};
</script>
