<template>
    <div class="flex flex-col items-center p-3 bg-gradient-to-b from-black/50 to-black/0 rounded-lg text-sm font-light text-yellow-500">
        <span class="font-mono text-5xl text-white">
            <span>{{ value }}</span>
        </span>
        {{ unit }}
    </div>
</template>
  
<script setup>
const props = defineProps({
    value: Number,
    unit: String,
})
</script>
  