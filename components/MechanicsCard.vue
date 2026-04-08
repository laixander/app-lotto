<template>
    <div class="flex flex-col gap-8 p-4 rounded bg-gradient-to-b from-violet-400/[0.08]">
        <h2 class="text-center text-emerald-500 text-xl font-bold p-4 rounded bg-black/25">{{ gametitle }} Mechanics</h2>
        <slot></slot>
        <div class="self-end mt-auto">
            <bot-mascot />
        </div>
    </div>
</template>

<script setup>
    const props = defineProps({
        gametitle: String
    })
</script>