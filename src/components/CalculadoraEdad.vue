<script setup>
import {ref} from 'vue'
const edad = ref ('')
const f_nacimiento = ref(0)
function CalcularEdad(){                
    const actual=new Date().getFullYear()
    edad.value = actual-f_nacimiento.value
}

</script> 

<template>
    <div>
        <h1>Calculadora d Edad</h1>
        <input type="number" placeholder="Ingresa tu edad"/>
        <button>Calcular</button>
        <p> Tu edad es : {{ edad }}</p>
    </div>
</template>