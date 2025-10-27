<script setup lang="ts">
import { ref, computed, defineEmits, onMounted } from 'vue';

interface Cell {
  number: number | null;
}

const emit = defineEmits(['save', 'close']);
const grid = ref<Cell[][]>([]);
const validationErrors = ref<boolean[][]>([]);

const initializeGrid = () => {
  grid.value = Array.from({ length: 6 }, () =>
    Array.from({ length: 10 }, () => ({ number: null }))
  );
  validationErrors.value = Array.from({ length: 6 }, () =>
    Array.from({ length: 10 }, () => false)
  );
};

const isCorrect = (num: number | null): boolean => {
  if (num === null || num < 10 || num > 99) return false;
  const tens = Math.floor(num / 10);
  const ones = num % 10;
  return (tens + ones) % 2 === 0;
};

const correctCount = computed(() => {
  return grid.value.flat().filter(cell => isCorrect(cell.number)).length;
});


const validateCell = (cell: Cell, rowIndex: number, cellIndex: number): boolean => {
  const isValid = cell.number !== null && cell.number >= 10 && cell.number <= 99;
  if (validationErrors.value[rowIndex]) {
    validationErrors.value[rowIndex][cellIndex] = !isValid;
  }
  return isValid;
};

const validateInput = (event: Event, cell: Cell, rowIndex: number, cellIndex: number) => {
  const input = event.target as HTMLInputElement;
  
  // Limit input to 2 digits
  if (input.value.length > 2) {
    input.value = input.value.slice(0, 2);
  }
  
  let value = parseInt(input.value, 10);
  if (isNaN(value)) {
    cell.number = null;
  } else {
    if (value > 99) {
      value = parseInt(input.value.slice(0, 2), 10);
    }
    cell.number = value;
  }
  
  // Validate the cell and update error state
  validateCell(cell, rowIndex, cellIndex);
};

const generateGrid = () => {
  const allNumbers = Array.from({ length: 90 }, (_, i) => i + 10);
  const correctNumbers: number[] = [];
  const incorrectNumbers: number[] = [];

  allNumbers.forEach(num => {
    if (isCorrect(num)) {
      correctNumbers.push(num);
    } else {
      incorrectNumbers.push(num);
    }
  });

  const shuffle = (arr: number[]) => arr.sort(() => Math.random() - 0.5);
  shuffle(correctNumbers);
  shuffle(incorrectNumbers);

  const selectedCorrect = correctNumbers.slice(0, 18);
  const selectedIncorrect = incorrectNumbers.slice(0, 42);

  const gridNumbers = shuffle([...selectedCorrect, ...selectedIncorrect]);

  const newGrid: Cell[][] = Array.from({ length: 6 }, () => []);
  for (let i = 0; i < gridNumbers.length; i++) {
    const row = Math.floor(i / 10);
    const number = gridNumbers[i];
    if (number !== undefined && newGrid[row]) {
      newGrid[row].push({ number });
    }
  }
  grid.value = newGrid;
  
  // Reset validation errors for generated grid
  validationErrors.value = Array.from({ length: 6 }, () =>
    Array.from({ length: 10 }, () => false)
  );
};

const saveGrid = () => {
  // Validate all cells before saving
  let hasErrors = false;
  for (let rowIndex = 0; rowIndex < grid.value.length; rowIndex++) {
    const row = grid.value[rowIndex];
    if (row) {
      for (let cellIndex = 0; cellIndex < row.length; cellIndex++) {
        const cell = row[cellIndex];
        if (cell && !validateCell(cell, rowIndex, cellIndex)) {
          hasErrors = true;
        }
      }
    }
  }
  
  if (hasErrors) {
    alert('Please fill in all cells with valid 2-digit numbers (10-99).');
    return;
  }
  
  if (correctCount.value !== 18) {
    alert('The grid must contain exactly 18 correct answers.');
    return;
  }
  emit('save', grid.value);
};

const closeModal = () => {
  emit('close');
};

onMounted(() => {
  initializeGrid();
});
</script>

<template>
  <div class="modal-overlay">
    <div class="modal-content">
      <div class="modal-header">
        <div>grid: {{ grid }}</div>
        <h2>Create Grid</h2>
        <div class="counter" :class="{ error: correctCount > 18 }">
          {{ correctCount }} / 18 correct answers
          <span v-if="correctCount > 18" class="warning-text">(must be 18)</span>
        </div>
      </div>
      <div class="grid-editor">
        <div v-for="(row, rowIndex) in grid" :key="rowIndex" class="grid-row">
          <input
            v-for="(cell, cellIndex) in row"
            :key="cellIndex"
            type="number"
            :value="cell.number"
            @input="validateInput($event, cell, rowIndex, cellIndex)"
            class="grid-input"
            :class="{ 
              correct: isCorrect(cell.number),
              error: validationErrors[rowIndex] && validationErrors[rowIndex][cellIndex]
            }"
            min="10"
            max="99"
            maxlength="2"
          />
        </div>
      </div>
      <div class="modal-actions">
        <button @click="generateGrid">Generate</button>
        <button @click="saveGrid" :disabled="correctCount !== 18">Save</button>
        <button @click="closeModal">Close</button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal-content {
  background-color: white;
  padding: 2rem;
  border-radius: 8px;
  width: 90%;
  max-width: 900px;
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.counter {
  font-size: 1.1rem;
  font-weight: bold;
}

.counter.error {
  color: #dc3545;
}

.warning-text {
  font-size: 0.9rem;
  font-weight: normal;
}

.grid-editor {
  display: grid;
  grid-template-columns: repeat(10, 1fr);
  gap: 5px;
  margin-bottom: 1rem;
}

.grid-input {
  width: 100%;
  padding: 0.5rem;
  text-align: center;
  border: 1px solid #ccc;
  border-radius: 4px;
  appearance: textfield; /* Standard */
  -moz-appearance: textfield; /* Firefox */
}

.grid-input::-webkit-outer-spin-button,
.grid-input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

.grid-input.correct {
  background-color: #d4edda;
  border-color: #c3e6cb;
}

.grid-input.error {
  background-color: #f8d7da;
  border-color: #f5c6cb;
  border-width: 2px;
}

.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
}
</style>
