<template>
  <div class="flex items-center justify-between p-4 bg-neutral-900 rounded-lg">
    <div class="flex items-center gap-4">
      <span class="text-lg font-semibold text-neutral-50">
        Sortowanie po dacie
      </span>

      <button
        @click="handleSortByDate"
        class="flex items-center gap-2 px-4 py-2 cursor-pointer rounded-lg transition-colors duration-200"
        :class="
          selectedDateSort === null
            ? 'bg-neutral-700 hover:bg-neutral-600'
            : 'bg-blue-500 hover:bg-blue-600'
        "
      >
        <span class="text-sm font-medium text-white">
          {{ dateSortLabel }}
        </span>

        <svg
          v-if="selectedDateSort !== null"
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="2"
          stroke="currentColor"
          class="w-5 h-5 transition-transform duration-200"
          :class="selectedDateSort ? 'rotate-180' : 'rotate-0'"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M19.5 13.5 12 21m0 0-7.5-7.5M12 21V3"
          />
        </svg>
      </button>
    </div>

    <div class="flex flex-col items-center gap-3">
      <span class="text-lg font-semibold text-neutral-50">
        Sortowanie według popularności
      </span>
      <div class="flex gap-5">
        <label
          v-for="(isSelected, reaction) in selectedReactions"
          :key="reaction"
          class="flex flex-col items-center gap-1 group"
        >
          <input
            :checked="isSelected"
            type="checkbox"
            class="w-6 h-6 rounded bg-neutral-950 text-blue-500 focus:ring-2 focus:ring-blue-500 cursor-pointer"
            @click="handleSortByReaction(reaction)"
          />
          <span class="text-2xl group-hover:scale-110 transition-transform">
            {{ reaction }}
          </span>
        </label>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, computed } from "vue";
import { AVAILABLE_REACTIONS } from "@/constants/reactions";

const emit = defineEmits(["sortByReaction", "sortByDate"]);

const selectedReactions = reactive(
  AVAILABLE_REACTIONS.reduce((acc, emoji) => {
    acc[emoji] = false;
    return acc;
  }, {})
);

const handleSortByReaction = (reaction) => {
  if (selectedReactions[reaction]) {
    selectedReactions[reaction] = false;
    emit("sortByReaction", null);
    return;
  }
  
  Object.keys(selectedReactions).forEach(key => {
    selectedReactions[key] = (key === reaction);
  });
  
  emit("sortByReaction", reaction);
};

const selectedDateSort = ref(null);

const dateSortLabel = computed(() => {
  if (selectedDateSort.value === null) return "Brak";
  return selectedDateSort.value ? "Najstarsze" : "Najnowsze";
});

const handleSortByDate = () => {
  if (selectedDateSort.value === null) {
    selectedDateSort.value = false;
  } else if (selectedDateSort.value === false) {
    selectedDateSort.value = true;
  } else {
    selectedDateSort.value = null;
  }

  emit("sortByDate", selectedDateSort.value);
};
</script>
