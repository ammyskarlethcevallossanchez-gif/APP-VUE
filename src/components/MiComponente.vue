<script setup>
import { ref } from 'vue';
const message = ref ('hola mundo')
const text = ref ('0')

const counter = ref (0)
function increment() { 
counter.value++

}

function onInput(e){
    text.value = e.target.value
}
</script>
<template>
    <div id="center">
        
        <input type="text" v-model="message" placeholder="Escribe algo..."/>   
        <h1> {{ message }}</h1>
        <button @click="increment">Contar</button>
        <p>El contador es:
        {{ count }}
        </p>


    </div>
</template>