<script>
import TaskItem from './components/TaskItem.vue'

export default {
  name: 'App',
  components: {
    TaskItem
  },
  data() {
    return {
      tasks: [
        { id: 1, title: 'Первая задача', text: 'Описание первой задачи' },
        { id: 2, title: 'Вторая задача', text: 'Описание второй задачи' },
        { id: 3, title: 'Третья задача', text: 'Описание третьей задачи' }
      ]
    }
  }
}
</script>

<template>
  <div id="app">
    <h1>Список дел</h1>
    <TaskItem 
      v-for="task in tasks" 
      :key="task.id" 
      :task="task" 
    />
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background:  #ffb6c1 ;
 
}

#app {
  font-family: 'Comic Sans MS', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  max-width: 800px;
  margin: 0 auto;
  padding: 40px 20px;
}

h1 {
  color: #fff;
  text-align: center;
  font-size: 2.5em;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
  margin-bottom: 30px;
}
</style>
