<template>
    <div class="flex flex-col items-center border-4 border-green-600 px-2 rounded-xl lg:col-span-2">
        <div class="flex items-center justify-center gap-4 h-full">
            <slot></slot>
        </div>
        <div class="text-white flex justify-between items-center w-full">
            <div class="w-full text-sm text-center">
                <span class="text-white/50">Draw Date: </span>{{ date }}
            </div>
            <div class="w-full bg-green-600 px-2 py-1 rounded-lg rounded-b-none inline-block text-sm text-white text-center uppercase font-bold self-bottom antialiased">
                {{ title }}
            </div>
            <div class="w-full text-sm text-center">
                <span class="text-white/50">Winner: </span>{{ winners }}
            </div>
        </div>
    </div>
</template>

<script setup>
    const props = defineProps({
        date: String,
        title: String,
        winners: String
    })
</script>