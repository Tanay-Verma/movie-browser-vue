<script setup lang="ts">
import type { MovieDetail } from "@/types/Movie.type";
import { onMounted, ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const movieId = route.params.id as string;
const movieDetails = ref<MovieDetail>()
onMounted(async () => {
  const cachedMovieDetails = localStorage.getItem(movieId);
  if (cachedMovieDetails) {
    movieDetails.value = JSON.parse(cachedMovieDetails) as MovieDetail
  } else {
    try {
      const response = await
        fetch(`https://api.themoviedb.org/3/movie/${movieId}?api_key=${import.meta.env.VITE_TMDB_API_KEY}`);
      const data = await response.json();
      movieDetails.value = data;

      localStorage.setItem(movieId, JSON.stringify(data))
    } catch (error) {
      console.error(`Error fetching movie details: ${error}`);
    }
  }
});
</script>

<template>
  <div v-if="movieDetails" class="movie-detail-container">
    <img :src="`https://image.tmdb.org/t/p/w500${movieDetails.poster_path}`" :alt="movieDetails.title"
      class="movie-poster" />
    <div class="movie-info">
      <h1>{{ movieDetails.title }}</h1>
      <p class="tagline">{{ movieDetails.tagline }}</p>
      <h2>Overview</h2>
      <p>{{ movieDetails.overview }}</p>
      <p><strong>Release Date:</strong> {{ movieDetails.release_date }}</p>
      <p><strong>Rating:</strong> {{ movieDetails.vote_average.toFixed(1) }} / 10</p>
    </div>
  </div>
  <div v-else>
    <p>Loading details...</p>
  </div>
</template>

<style lang="css" scoped>
.movie-detail-container {
  display: flex;
  gap: 24px;
  padding: 20px;
}

.movie-poster {
  width: 200px;
  height: auto;
  border-radius: 8px;
}

.movie-info {
  flex: 1;
}

.tagline {
  font-style: italic;
  opacity: 0.8;
}
</style>
