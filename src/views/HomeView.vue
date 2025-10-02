<script setup lang="ts">
import type { Movie } from "@/types/Movie.type";
import { onMounted, ref } from "vue";
const movies = ref<Movie[]>([]);
onMounted(async () => {
  const cachedMovies = localStorage.getItem("popularMovies");

  if (cachedMovies) {
    movies.value = JSON.parse(cachedMovies);
  } else {
    // Fetch movie here
    try {
      const response = await
        fetch(`https://api.themoviedb.org/3/movie/popular?api_key=${import.meta.env.VITE_TMDB_API_KEY}`);
      const data = await response.json();
      movies.value = data.results;

      localStorage.setItem("popularMovies", JSON.stringify(data.results));
    } catch (error) {
      console.error('Error fetching movies:', error);
    }
  }
})
</script>

<template>
  <main>
    <h1>Popular Movies </h1>
    <div v-if="movies.length > 0" class="movie-grid">
      <RouterLink v-for="movie in movies" :key="movie.id" class="movie-card" :to="`/movie/${movie.id}`">
        <img :src="'https://image.tmdb.org/t/p/w500' + movie.poster_path" :alt="movie.title" />
        <h3>{{ movie.title }}</h3>
        <p><strong>Released:</strong> {{ movie.release_date }}</p>
      </RouterLink>
    </div>
    <p v-else>
      Loading movies...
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

.movie-card h3 {
  font-size: 1em;
  margin: 8px 0;
}
</style>
