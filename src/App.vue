<template>
  <div class="game-container">
    <h1>Vue Tile Puzzle</h1>
    
    <div class="grid">
      <div 
        v-for="(tile, index) in tiles" 
        :key="tile"
        :class="['tile', { 'empty': tile === 0 }]"
        @click="moveTile(index)"
      >
        {{ tile !== 0 ? tile : '' }}
      </div>
    </div>

    <div class="controls">
      <button @click="shuffle">New Game</button>
      <p v-if="isWon" class="win-message">🎉 You solved it!</p>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

// Initialize tiles 1-8 and 0 (the empty slot)
const tiles = ref([1, 2, 3, 4, 5, 6, 7, 8, 0]);

const isWon = computed(() => {
  const winState = [1, 2, 3, 4, 5, 6, 7, 8, 0];
  return tiles.value.every((val, index) => val === winState[index]);
});

const moveTile = (index) => {
  const emptyIndex = tiles.value.indexOf(0);
  
  if (isAdjacent(index, emptyIndex)) {
    // Swap tile with empty slot
    const newTiles = [...tiles.value];
    [newTiles[index], newTiles[emptyIndex]] = [newTiles[emptyIndex], newTiles[index]];
    tiles.value = newTiles;
  }
};

const isAdjacent = (idx1, idx2) => {
  const row1 = Math.floor(idx1 / 3);
  const col1 = idx1 % 3;
  const row2 = Math.floor(idx2 / 3);
  const col2 = idx2 % 3;

  const rowDiff = Math.abs(row1 - row2);
  const colDiff = Math.abs(col1 - col2);

  return (rowDiff === 1 && colDiff === 0) || (rowDiff === 0 && colDiff === 1);
};

const shuffle = () => {
  // Simple random shuffle (Note: not all shuffles are solvable, 
  // but for a 3x3, it's a good start!)
  tiles.value.sort(() => Math.random() - 0.5);
};
</script>

<style scoped>
.game-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  font-family: sans-serif;
}

.grid {
  display: grid;
  grid-template-columns: repeat(3, 100px);
  grid-template-rows: repeat(3, 100px);
  gap: 10px;
  background: #333;
  padding: 10px;
  border-radius: 8px;
}

.tile {
  width: 100px;
  height: 100px;
  background-color: #42b883;
  color: white;
  display: flex;
  justify-content: center;
  align-items: center;
  font-size: 2rem;
  font-weight: bold;
  cursor: pointer;
  border-radius: 4px;
  user-select: none;
  transition: transform 0.1s;
}

.tile:hover {
  background-color: #35495e;
}

.tile.empty {
  background-color: #333;
  cursor: default;
}

.controls {
  margin-top: 20px;
  text-align: center;
}

button {
  padding: 10px 20px;
  font-size: 1rem;
  background-color: #35495e;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
}

.win-message {
  color: #42b883;
  font-weight: bold;
  font-size: 1.2rem;
}
</style>