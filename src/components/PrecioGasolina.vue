<script setup>
import { ref } from 'vue';
const dinero = ref(0);
const PrecioGasolina = 3.312 // Precio por galón
const Galones = ref(0);
function calcularGalones() {
    Galones.value = (dinero.value / PrecioGasolina).toFixed(2);
}
</script>
<template>
    <div class="PrecioGasolina"> 
        <h2>Calculadora de precio de Gasolina</h2>
        <p> Ingrese la cantidad de dinero:</p>
        <input type="number" v-model="dinero">
        <button @click="calcularGalones">Calcular</button>
        <p>Galones de gasolina: {{ Galones }}</p>
    </div>
</template>
