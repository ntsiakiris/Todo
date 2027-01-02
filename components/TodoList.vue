<template>
  <div class="container mt-5">
    <h1 class="mb-4 text-center">To-Do List</h1>
    <AddTodo @add="addTodo" />
    <p v-if="todos.length" class="text-muted">
      {{ remainingCount }} {{ remainingCount === 1 ? 'task' : 'tasks' }} remaining
    </p>
    <div v-if="todos.length" class="btn-group btn-group-sm mb-3">
      <button
        v-for="option in filters"
        :key="option"
        @click="filter = option"
        class="btn btn-outline-primary"
        :class="{ active: filter === option }"
        :aria-pressed="filter === option"
      >
        {{ option }}
      </button>
    </div>
    <p v-if="loaded && !filteredTodos.length" class="text-center text-muted">{{ emptyMessage }}</p>
    <ul class="list-group">
      <TodoItem
        v-for="todo in filteredTodos"
        :key="todo.id"
        :todo="todo"
        @remove="removeTodo"
        @edit="editTodo"
        @toggle="toggleTodo"
      />
    </ul>
    <button v-if="remainingCount" @click="markAllDone" class="btn btn-sm btn-outline-success mt-3 me-2">
      Mark all as done
    </button>
    <button v-if="hasCompleted" @click="clearCompleted" class="btn btn-sm btn-outline-secondary mt-3">
      Clear completed
    </button>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onMounted } from 'vue';
import { v4 as uuidv4 } from 'uuid';
import AddTodo from './AddTodo.vue';
import TodoItem from './TodoItem.vue';

interface Todo {
  id: string;
  text: string;
  done?: boolean;
}

const todos = ref<Todo[]>([]);

const loaded = ref(false);

const filters = ['All', 'Active', 'Done'] as const;

const filter = ref<(typeof filters)[number]>('All');

const filteredTodos = computed(() => {
  if (filter.value === 'Active') return todos.value.filter(todo => !todo.done);
  if (filter.value === 'Done') return todos.value.filter(todo => todo.done);
  return todos.value;
});

const remainingCount = computed(() => todos.value.filter(todo => !todo.done).length);

// Show the number of remaining tasks in the browser tab title
useHead({
  title: () => (remainingCount.value ? `(${remainingCount.value}) To-Do List` : 'To-Do List'),
});

const emptyMessage = computed(() => {
  if (!todos.value.length) return 'No tasks yet. Add one above!';
  return filter.value === 'Active' ? 'No active tasks.' : 'No completed tasks.';
});

const hasCompleted = computed(() => todos.value.some(todo => todo.done));

// Load todos from LocalStorage on mount
onMounted(() => {
  const savedTodos = localStorage.getItem('todos');
  if (savedTodos) {
    todos.value = JSON.parse(savedTodos);
  }
  loaded.value = true;
});

// Watch for changes and update LocalStorage
watch(todos, (newTodos) => {
  localStorage.setItem('todos', JSON.stringify(newTodos));
}, { deep: true });

const addTodo = (text: string) => {
  todos.value.push({ id: uuidv4(), text });
};

const removeTodo = (id: string) => {
  todos.value = todos.value.filter(todo => todo.id !== id);
};

const markAllDone = () => {
  todos.value.forEach(todo => {
    todo.done = true;
  });
};

const clearCompleted = () => {
  todos.value = todos.value.filter(todo => !todo.done);
};

const editTodo = (id: string, newText: string) => {
  const todo = todos.value.find(todo => todo.id === id);
  if (todo) {
    todo.text = newText;
  }
};

const toggleTodo = (id: string) => {
  const todo = todos.value.find(todo => todo.id === id);
  if (todo) {
    todo.done = !todo.done;
  }
};
</script>
