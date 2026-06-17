<script setup>
import { ref } from 'vue';
const message = ref ('hola mundo')

const counter = ref (0)
</script>
<template>
    <div id="center">
        <h1> {{ message }}</h1>
        {{ counter }}

    </div>
</template>
<style>

.title {
    color: red 
}
</style>