<script setup lang="ts">

import { useId } from "vue";
import type {Todo} from "./type";

const props = defineProps<{
    todo:Todo
}>()

const checkboxId = useId();

const emit = defineEmits<{
    toggle:[id:number],
    delete:[id:number]
}>()

const toggleTodo = () => {
    emit('toggle', props.todo.id)
}

const deleteTodo = () => {
    emit('delete', props.todo.id)
}

</script>

<template>
    <li class="todo-item" :class="{completed: todo.completed}">
        <input 
        :id="checkboxId"
        type="checkbox"
        class="todo-checkbox"
        :checked="todo.completed"
        @change="toggleTodo"
        />
        <label :for="checkboxId">
            <span class="todo-text">{{ todo.text }}</span>
        </label>
        <button type="button" class="delete-btn" @click="deleteTodo">삭제</button>
    </li>
</template>

<style scoped>

.todo-item{
    display: flex;
    align-items: center;
    padding:1rem;
    border-bottom: 1px solid #222;
    transition: all .2s;

    label{
        margin:0 1rem;
        flex:1;
    }
}

.todo-item:hover{
    background-color: dodgerblue;
    color:blueviolet;
}

.todo-item.completed{
    background-color: red;
    color:bisque;
}

.todo-item.completed .todo-text{
    text-decoration: line-through;
}

.delete-btn{
    padding:5px 10px;
    background-color:aquamarine;
    cursor:pointer;
    font-size:14px;

    &:hover{
        background-color:aliceblue;
    }
}

</style>