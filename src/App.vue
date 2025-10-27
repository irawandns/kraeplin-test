<script setup lang="ts">
import { ref, computed } from 'vue';
import GridEditor from './components/GridEditor.vue';

// --- Interfaces ---
interface CellData {
  number: number;
}

interface TestCell {
  number: number;
  isCorrect: boolean;
  selected: boolean;
  isWrong: boolean;
}

// --- Component State ---
const grids = ref<CellData[][][]>([]);
const activeGrid = ref<TestCell[][] | null>(null);
const showModal = ref(false);

const selectedCorrectCount = computed(() => {
  if (!activeGrid.value) return 0;
  return activeGrid.value.flat().filter(cell => cell.selected && cell.isCorrect).length;
});

// --- Grid Management ---
const openGridEditor = () => {
  showModal.value = true;
};

const closeGridEditor = () => {
  showModal.value = false;
};

const saveGrid = (newGrid: CellData[][]) => {
  grids.value.push(newGrid);
  closeGridEditor();
};

const startTest = (gridData: CellData[][]) => {
  const testGrid: TestCell[][] = gridData.map(row =>
    row.map(cell => {
      const tens = Math.floor(cell.number / 10);
      const ones = cell.number % 10;
      return {
        ...cell,
        isCorrect: (tens + ones) % 2 === 0,
        selected: false,
        isWrong: false,
      };
    })
  );
  activeGrid.value = testGrid;
};

const backToGridList = () => {
  activeGrid.value = null;
};

// --- Test Logic ---
const handleSelection = (cell: TestCell) => {
  if (cell.isWrong) {
    return;
  }

  if (cell.isCorrect) {
    cell.selected = !cell.selected;
  } else {
    cell.isWrong = true;
  }
};
</script>

<template>
  <div id="app-container">
    <div v-if="!activeGrid">
      <h1>Kraeplin Test Grids</h1>
      <button @click="openGridEditor">Create New Grid</button>
      <div v-for="(grid, index) in grids" :key="index" class="grid-list-item">
        <span>Grid {{ index + 1 }}</span>
        <button @click="startTest(grid)">Start Test</button>
      </div>
    </div>

    <div v-else>
      <button @click="backToGridList">Back to List</button>
      <h1>Even Sum Digit Selection Test</h1>
      <div>activeGrid: {{ activeGrid }}</div>
      <p class="tracker">Masukkan 18 jawaban benar: {{ selectedCorrectCount }} jawaban benar.</p>
      <div class="grid">
        <div v-for="(row, rowIndex) in activeGrid" :key="rowIndex" class="grid-row">
          <div
            v-for="(cell, cellIndex) in row"
            :key="cellIndex"
            class="grid-cell"
            :class="{ selected: cell.selected, wrong: cell.isWrong }"
            @click="handleSelection(cell)"
          >
            {{ cell.number }}
          </div>
        </div>
      </div>
    </div>

    <GridEditor v-if="showModal" @save="saveGrid" @close="closeGridEditor" />
  </div>
</template>

<style scoped>
#app-container {
  font-family: sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem;
  text-align: center;
}

.grid-list-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem;
  border: 1px solid #ccc;
  border-radius: 8px;
  margin-top: 1rem;
}

.tracker {
  font-size: 1.2rem;
  margin-bottom: 1.5rem;
  color: #333;
}

.grid {
  display: grid;
  grid-template-columns: repeat(10, 1fr);
  gap: 8px;
  border: 1px solid #ccc;
  padding: 10px;
  border-radius: 8px;
  background-color: #f9f9f9;
}

.grid-cell {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 50px;
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 6px;
  cursor: pointer;
  font-size: 1.5rem;
  font-weight: bold;
  transition: background-color 0.2s, color 0.2s, transform 0.1s;
  user-select: none;
}

.grid-cell:not(.wrong):hover {
  background-color: #f0f0f0;
}

.grid-cell.selected {
  background-color: #007bff;
  color: white;
  border-color: #0056b3;
  transform: scale(1.05);
}

.grid-cell.wrong {
  background-color: #dc3545;
  color: white;
  cursor: not-allowed;
}
</style>