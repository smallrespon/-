<script setup>
import { ref } from "vue";

const todos = ref([
 
]);

const newTodoText = ref("");

const addTodo = () => {
  if (newTodoText.value.trim()) {
    todos.value.push({
      id: Date.now(),
      text: newTodoText.value,
    });
    newTodoText.value = "";
  }
};

const removeTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id);
};

const clearAll = () => {
  todos.value = [];
};
</script>

<template>
  <div class="todo-container">
    <h1 class="title">本周待办事项</h1>

    <ul class="todo-list">
      <li v-for="todo in todos" :key="todo.id" class="todo-item">
        <span>{{ todo.text }}</span>
        <button @click="removeTodo(todo.id)" class="delete-btn">删除</button>
      </li>
    </ul>

    <div class="input-group">
      <input
        v-model="newTodoText"
        @keyup.enter="addTodo"
        placeholder="请输入待办事项..."
        class="todo-input"
      />
      <button @click="addTodo" class="add-btn">添加</button>
    </div>

    <div class="footer" v-if="todos.length > 0">
      <button @click="clearAll" class="clear-btn">清空所有</button>
    </div>
  </div>
</template>

<style scoped>
.todo-container {
  background-color: #f5f5f5;
  padding: 30px;
  border-radius: 8px;
  max-width: 600px;
  margin: 50px auto;
  font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
}

.title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 24px;
  font-weight: bold;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  background-color: white;
  padding: 15px 20px;
  margin-bottom: 15px;
  border-radius: 5px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

.todo-item span {
  font-size: 16px;
  color: #333;
}

.delete-btn {
  background-color: #dc3545;
  color: white;
  border: none;
  padding: 8px 15px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.delete-btn:hover {
  background-color: #c82333;
}

.input-group {
  display: flex;
  margin-top: 30px;
  gap: 10px;
}

.todo-input {
  flex: 1;
  padding: 12px 15px;
  border: 2px solid #007bff;
  border-radius: 5px;
  outline: none;
  font-size: 16px;
}

.todo-input::placeholder {
  color: #999;
}

.add-btn {
  background-color: #007bff;
  color: white;
  border: none;
  padding: 0 25px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
}

.add-btn:hover {
  background-color: #0056b3;
}

.footer {
  text-align: center;
  margin-top: 30px;
}

.clear-btn {
  background-color: #6c757d;
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 14px;
}

.clear-btn:hover {
  background-color: #5a6268;
}
</style>
