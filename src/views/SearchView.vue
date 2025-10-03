<script setup lang="ts">
import type { Movie } from "@/types/Movie.type";
import { onMounted, ref, watch } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const query = ref(route.query.query || "");
const searchResults = ref<Movie[]>([]);

const fetchSearchResults = async () => {
  if (!query.value) return;
  try {
    const response = await fetch(`https://api.themoviedb.org/3/search/movie?query=${query.value}&api_key=${import.meta.env.VITE_TMDB_API_KEY}`);
    const data = await response.json();
    searchResults.value = data.results;
  } catch (error) {
    console.error(`Error fetching search results: ${error}`);
  }
};

onMounted(fetchSearchResults);

watch(() => route.query.query, (newQuery) => {
  query.value = newQuery || "";
  fetchSearchResults();
})

</script>

<template>
  <main>
    <h1>Search Results for "{{ query }}"</h1>
    <div v-if="searchResults.length > 0" class="movie-grid">
      <RouterLink v-for="movie in searchResults" :key="movie.id" class="movie-card" :to="`/movie/${movie.id}`">
        <img v-if="movie.poster_path" :src="'https://image.tmdb.org/t/p/w500' + movie.poster_path" :alt="movie.title" />
        <div v-else class="no-poster">No Image</div>
        <h3>{{ movie.title }}</h3>
        <p><strong>Released:</strong> {{ movie.release_date }}</p>
      </RouterLink>
    </div>
    <p v-else>
      No Results found.
    </p>
  </main>
</template>

<style lang="css" scoped>
.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 16px;
}

.movie-card {
  text-align: center;
  text-decoration: none;
  color: inherit;
}

.movie-card img {
  height: auto;
  width: 100%;
  border-radius: 8px;
}

.no-poster {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 300px;
  background-color: #333;
  color: #ccc;
  border-radius: 8px;
}
</style>
