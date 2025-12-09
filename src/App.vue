<template>
  <main class="container overflow-auto px-8 max-w-3xl mx-auto bg-gray-100">
    <header class="sticky top-0">
      <div class="flex flex-row gap-6 items-center p-2">
        <h1 class="text-2xl font-extrabold">Komentarze</h1>
        <span class="bg-gray-300 px-2 py-1 rounded-md text-lg font-bold">
          {{ commentsCount }}
        </span>
      </div>
    </header>
    <div class="p-3 flex justify-center">
      <comments-wrapper :comments="comments" />
    </div>
  </main>
</template>

<script>
import comments from "../public/comments.json";
import CommentsWrapper from "./components/CommentsWrapper.vue";

export default {
  components: {
    CommentsWrapper,
  },
  data() {
    return {
      comments: comments,
    };
  },
  computed: {
    commentsCount() {
      return this.comments.length;
    },
  },
};
</script>
