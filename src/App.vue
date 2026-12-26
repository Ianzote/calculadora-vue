<script setup>
import { ref, computed } from 'vue';

const numero1 = ref(0);
const numero2 = ref(0);
const operacao = ref('soma');

const resultado = computed(() => {
    const a = Number(numero1.value);
    const b = Number(numero2.value);

    switch (operacao.value) {
        case 'soma':
            return a + b;
        case 'subtracao':
            return a - b;
        case 'multiplicacao':
            return a * b;
        case 'divisao':
            return b === 0 ? 'Não é possível dividir por zero' : a / b;
        default:
            return 0;
    }
});
</script>

<template>
    <main class="calculadora">
        <h1>Calculadora aritmética</h1>

        <label for="numero1">Primeiro número</label>
        <input id="numero1" type="number" v-model="numero1" />

        <label for="operacao">Operação</label>
        <select id="operacao" v-model="operacao">
            <option value="soma">Soma (+)</option>
            <option value="subtracao">Subtração (-)</option>
            <option value="multiplicacao">Multiplicação (×)</option>
            <option value="divisao">Divisão (÷)</option>
        </select>

        <label for="numero2">Segundo número</label>
        <input id="numero2" type="number" v-model="numero2" />

        <p class="resultado">Resultado: {{ resultado }}</p>
    </main>
</template>

<style scoped>
.calculadora {
    max-width: 360px;
    margin: 40px auto;
    padding: 24px;
    display: flex;
    flex-direction: column;
    gap: 8px;
    font-family: Arial, Helvetica, sans-serif;
}

input,
select {
    padding: 10px;
    font-size: 16px;
}

.resultado {
    font-size: 20px;
    font-weight: bold;
}
</style>
