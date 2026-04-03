<script setup>
import { ref } from 'vue'

const newTodo = ref('')
const todos = ref([])
const nextId = ref(1)

const addTodo = () => {
  if (newTodo.value.trim() === '') return;

  todos.value.push({ id: nextId.value++, text: newTodo.value.trim(), done: false });
  newTodo.value = '';
}

const removeTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <div class="todo-container">
    <h1>My Todo List</h1>
    <div class="input-area">
      <input
        type="text"
        v-model="newTodo"
        @keyup.enter="addTodo"
        placeholder="새로운 할 일을 입력 후 엔터"
      />
      <button @click="addTodo">추가</button>
    </div>

    <ul class="todo-list" v-if="todos.length > 0">
      <li v-for="todo in todos" :key="todo.id" class="todo-item">
        <input type = "checkbox " v-model="todo.done" class = "checkbox"/>
        <span :class="{ 'completed': todo.done }" class = "text">
          {{ todo.text }}
        </span>
        <button class="delete-btn" @click="removeTodo(todo.id)" style = "color: #ff4c4c;">삭제</button>
      </li>
    </ul>

    <p v-else class="empty-text">등록된 할 일이 없습니다. 할 일을 추가해 보세요.</p>
  </div>
</template>

<style scoped>
.todo-container {
  max-width: 520px;
  margin: 40px auto;
  padding: 24px;
  border: 1px solid #eee;
  border-radius: 12px;
  background: #fff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.06);
}

h1 {
  margin: 0 0 16px;
  font-size: 26px;
  color: #1f1f1f;
  text-align: center;
}

.input-area {
  display: flex;
  gap: 10px;
  margin-bottom: 16px;
}

.input-area input {
  flex: 1;
  padding: 10px 12px;
  border: 1px solid #ccc;
  border-radius: 8px;
  font-size: 15px;
}

.input-area button {
  padding: 10px 16px;
  border: none;
  border-radius: 8px;
  background: #1d72b8;
  color: white;
  font-weight: 700;
  cursor: pointer;
}

.todo-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 14px;
  border-bottom: 1px solid #eee;
  transition: background-color 0.2s;
}

.todo-item:hover {
  background: #f9f9f9;
}

.text {
  font-size: 16px;
  color: #333;
  flex: 1;
  margin-right: 10px;
}

.delete-btn {
  background: #e53935;
  color: #fff;
  border: none;
  padding: 8px 12px;
  cursor: pointer;
  border-radius: 6px;
  font-weight: bold;
}

.empty-text {
  text-align: center;
  color: #666;
  font-size: 15px;
}
</style>
