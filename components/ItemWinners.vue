<template>
    <div>
        <div class="text-white text-2xl font-semibold flex items-center gap-2 mb-4">
            <icon-chizcoin class="w-10" />
            {{ prize }}
        </div>
        <div class="text-white text-center p-3 rounded bg-gradient-to-b from-white/10">
            <div class="text-4xl font-semibold">{{ winners }}</div>
            <div class="text-sm font-light opacity-40">Winners</div>
            <div class="text-xs font-light opacity-80 bg-white/10 py-1.5 px-3 rounded inline-block mt-2">Drawn last {{ date }}</div>
        </div>
    </div>
</template>

<script setup>
    const props = defineProps({
        prize: String,
        winners: String,
        date: String
    })
</script>