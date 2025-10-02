<template>
  <header class="app-header">
    <RouterLink to="/" class="logo">
      <h1>
        Movie Browser
      </h1>
    </RouterLink>
    <div class="search-bar">
      <input type="text" placeholder="Search for a movie..." />
    </div>
  </header>
</template>

<style lang="css" scoped>
.app-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px;
  background-color: #1c1c1c;
  color: white;
}

.logo {
  text-decoration: none;
  color: inherit;
}

h1 {
  font-size: 1.5em;
  background-color: transparent;
  color: white;
  font-weight: 400;
}

.search-bar input {
  padding: 8px;
  border: none;
  border-radius: 4px;
}
</style>
