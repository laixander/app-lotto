<template>
    <div class="w-12 h-12 rounded-full text-xl text-white font-semibold flex justify-center items-center">
        {{ number }}
    </div>
</template>

<script setup>
    const props = defineProps({
        number: String
    })
</script>